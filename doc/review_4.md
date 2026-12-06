# Swappr — `dev` code review 4 (TP2 Group 8 feedback)

**Scope:** `dev` at `ac1478b6` (the same commit as `main` at the time of review), reviewed against
every finding in the **Grupo 8** block of
`Devolucion_TP2.pdf` (pages 9–10: 9 demo findings + 9 code findings, including the 6 “Bien”
acknowledgments).

**Verification performed:** read of the affected controllers, services, DAOs, JSPs, tags, message
bundles, mail templates and tests on `dev`; `git log -S` to find when each reported bug was
introduced or already fixed. Runtime checks of the JSP bindings were not possible in the fresh
checkout because `mail.properties` is not present, so 2.1 and 2.4 are traced statically
(`form:form` binding + `RequestContext.getBindStatus`).

**How to use the tracker:** every finding has one row. Links go to the full item below. Items
marked **Resolved** need no work; **Open** items are actionable now.

**Status legend:** 🕓 Open · ⚠️ Decision needed · ⚠️ Bigger refactor needed · ✅ Resolved · ❌ False positive.

- 🕓 **Open** — actionable now.
- ⚠️ **Decision needed** — a human must confirm the intended behaviour before changing anything.
- ⚠️ **Bigger refactor needed** — valid issue, but the fix is a broader redesign rather than a local patch.
- ✅ **Resolved** — addressed, or confirmed non-actionable.
- ❌ **False positive** — not a defect; do not flag again.

**Context on the grade:** the verdict was `TP2: 7` (`TP1: 3`, average 5). Three findings are marked
“error grave” (1.1, 1.3, 4.1); they are the ones that cost the most points.

## Status tracker

| Item | Brief description | Status |
|---|---|---|
| 1.1 | [Any already-verified account can be logged into with any code](#11-any-already-verified-account-can-be-logged-into-with-any-code) | 🕓 Open |
| 1.2 | [Programmatic login ignores suspension and email verification](#12-programmatic-login-ignores-suspension-and-email-verification) | 🕓 Open |
| 1.3 | [Cancelling a listing leaves pending-payment and trade offers alive](#13-cancelling-a-listing-leaves-pending-payment-and-trade-offers-alive) | 🕓 Open |
| 1.4 | [Listing status updates can resurrect a canceled listing](#14-listing-status-updates-can-resurrect-a-canceled-listing) | 🕓 Open |
| 2.1 | [The verify form returns a 500 for a wrong or expired code](#21-the-verify-form-returns-a-500-for-a-wrong-or-expired-code) | 🕓 Open |
| 2.2 | [Resend verification code fails when the identifier is typed by hand](#22-resend-verification-code-fails-when-the-identifier-is-typed-by-hand) | 🕓 Open |
| 2.3 | [Unauthenticated page requests return 401 instead of redirecting to login](#23-unauthenticated-page-requests-return-401-instead-of-redirecting-to-login) | 🕓 Open |
| 2.4 | [Admin catalog fails to render with pending catalog requests](#24-admin-catalog-fails-to-render-with-pending-catalog-requests) | ✅ Resolved |
| 3.1 | [Timestamps are absolute instead of relative](#31-timestamps-are-absolute-instead-of-relative) | 🕓 Open |
| 3.2 | [The purchase flow does not announce the proof-of-payment step](#32-the-purchase-flow-does-not-announce-the-proof-of-payment-step) | 🕓 Open |
| 3.3 | [Shipping versus in-person pickup is ambiguous](#33-shipping-versus-in-person-pickup-is-ambiguous) | ⚠️ Decision needed |
| 4.1 | [Translated fragments are concatenated with other elements](#41-translated-fragments-are-concatenated-with-other-elements) | 🕓 Open |
| 4.2 | [Bean-validation messages are missing for several forms](#42-bean-validation-messages-are-missing-for-several-forms) | 🕓 Open |
| 5.1 | [Admin authorization queries the database on every request](#51-admin-authorization-queries-the-database-on-every-request) | 🕓 Open |
| 6.1 | [Success paths of the central flows are untested](#61-success-paths-of-the-central-flows-are-untested) | 🕓 Open |

---

## 1. Critical security and data integrity

### 1.1 Any already-verified account can be logged into with any code

**Reported as:** “Se puede iniciar sesión como cualquier usuario ya verificado con cualquier
código… Esto es un error grave.”

`UserServiceImpl.verifyEmail` (`:213-216`) returns `ACCEPTED` as soon as the user is verified,
**without consulting the OTP**:

```java
final var user = maybeUser.get();
if (user.isVerified()) {
    return OneTimePasswordVerificationResult.ACCEPTED;
}
final var result = otpService.verify(user, otpValue);
```

`EmailVerificationController.verify` (`:57-62`) then treats `ACCEPTED` as “log the caller in”:

```java
if (result == OneTimePasswordVerificationResult.ACCEPTED) {
    authHelper.login(request, form.getUsernameOrEmail());
```

`/verify` is `@PreAuthorize("permitAll()")`, so this is an unauthenticated account takeover: `POST
/verify` with `usernameOrEmail=<victim>` and any non-empty `otp` opens a session as the victim with
no password. The test `UserServiceImplTest#testVerifyEmailAlreadyVerifiedUserIsAccepted` (`:225`)
locks the bug in, exactly as the verdict says.

**Note on the internal discussion:** the Discord thread read the finding as “the OTP is tied to the
user”. That is true only in the unverified branch. For a verified user the code is never checked,
which is what the professor is pointing at.

**Action:**
- Do not short-circuit to `ACCEPTED` for a verified user. Add a distinct result (e.g.
  `ALREADY_VERIFIED`) that the controller maps to “this account is already verified; sign in” — it
  must **not** call `authHelper.login`.
- Only log in when `otpService.verify(...)` returns `ACCEPTED` (i.e. the caller proved control of
  the mailbox in this transaction).
- Keep `notifyWelcome` on the unverified→verified transition only.
- Replace `testVerifyEmailAlreadyVerifiedUserIsAccepted` with a test asserting the result is not
  `ACCEPTED` and that the user is not marked verified/logged in by the service.

### 1.2 Programmatic login ignores suspension and email verification

**Reported as:** “La suspensión solo se respeta en el login: un usuario suspendido vuelve a entrar
recuperando la contraseña, porque `AuthHelper.login` no chequea si la cuenta está bloqueada.”

`AuthHelper.login` (`:38-46`) builds the authentication token by hand:

```java
final UserDetails ud = userDetailsService.loadUserByUsername(usernameOrEmail);
...
SecurityContextHolder.getContext().setAuthentication(
        new UsernamePasswordAuthenticationToken(ud, null, ud.getAuthorities()));
```

`AuthUserDetails` (`:15-22`) correctly maps `enabled = user.isVerified()` and `accountNonLocked =
!user.isSuspended()`, but those flags are only honoured by `DaoAuthenticationProvider` (the form
login). The hand-built token skips them. Two call sites exist:

- `/verify` (`EmailVerificationController:60`) — a suspended user hits 1.1 and gets a session.
- `/recovery/verification` (`PasswordRecoveryController:96`) — `PasswordRecoveryServiceImpl` sends
  the OTP to a suspended account and `verifyAndUpdatePassword` accepts it, so a suspended user can
  reset the password and be logged in. An unverified user can use the same path to obtain a session
  without ever verifying the email.

**Action:**
- Centralize the policy in one place: `AuthHelper.login` must consult the resolved
  `AuthUserDetails` (`isEnabled()`, `isAccountNonLocked()`) and refuse to create the session,
  returning a result (or throwing a dedicated exception) that the controller renders.
- Decide the surface behaviour: reuse the existing `LockedException`/`DisabledException` rendering
  on the login page, or add a dedicated error banner on `/verify` and `/recovery/verification`.
- Refuse recovery for suspended accounts in `PasswordRecoveryServiceImpl` (or at least in the
  login step), and keep the response non-enumerable.
- Consider a single service-level “can this user authenticate?” predicate on `User` so the check is
  testable without touching the web layer (controller/web tests are not written in this project).

### 1.3 Cancelling a listing leaves pending-payment and trade offers alive

**Reported as:** “Cuando un admin da de baja una publicación no se rechazan las ofertas con pago
pendiente ni las de trueque que la ofrecen, y quedan ofertas vivas sobre publicaciones canceladas…
Esto es un error grave.”

The code intended to fix this is present but **not wired**:

- `ListingCancellationServiceImpl.cancel` and `.cancelByAdmin` (`:39`, `:55`) both call
  `offerService.rejectPendingOffersForListing(id, null, false)`. The third argument selects
  `PENDING` only (`OfferJpaDao.rejectPendingOffers`, `:179-219`), so the accepted
  `PENDING_PAYMENT` offer survives.
- `OfferService.rejectTradeOffersForOfferedListing` (`OfferServiceImpl:434`) is **dead code** — no
  caller. `includePendingPayment` is never passed as `true` anywhere.
- Consequence on a `PENDING_TRANSACTION` listing: the listing becomes `CANCELED` but the buyer keeps
  the “attach proof of payment” CTA; the seller’s `confirmPayment` then fails with
  `BadParameterException("Listing is not in a pending transaction state")` (`ListingServiceImpl:228`),
  i.e. a 400 for a flow the UI still offers.
- Consequence for trades: an `ACTIVE` listing can be another user’s `offeredListing`; if its owner
  cancels it, the trade offer that offers it stays `PENDING`. `OfferServiceImpl.accept` (`:319-323`)
  later sets that offered listing to `SOLD` unconditionally (see 1.4).
- The verdict also notes the tests only cover error cases (`ListingCancellationServiceImplTest` has
  no success-path test), which is why the unwired fix went unnoticed.

**Action:**
- In `cancelByAdmin`: cancel the listing, reject **both** `PENDING` and `PENDING_PAYMENT` offers on
  it, and reject every cancellable offer that uses the listing as `offeredListing`.
- In `cancel` (seller): at minimum reject offers that use the listing as `offeredListing`; a seller
  cancellation of an `ACTIVE` listing can orphan a trade that references it.
- Add equivalent guards to the bulk release queries (see 1.4) and decide whether the second path
  notifies the counterparties (currently `rejectTradeOffersForOfferedListing` is silent).
- Add the success-path tests listed in 6.1.

### 1.4 Listing status updates can resurrect a canceled listing

`ListingJpaDao.updateStatus` (`:353-358`) and `updateStatusBulk` are unconditional, and several
callers use them without a state guard:

- `OfferServiceImpl.accept` (`:319-323`) — sets the offered listing to `SOLD`.
- `OfferServiceImpl.reject` (`:362-364`) / `withdraw` (`:393-396`) — set the offered listing back to `ACTIVE`.
- `OfferServiceImpl.cancelByAdmin` (`:714-720`) — sets the target and offered listings to `ACTIVE`.
- `rejectPendingOffersForListing` (`:415-423`) — bulk-sets offered listings to `ACTIVE`.
- `ListingJpaDao.releaseOfferedListingsForParticipant` (`:260-275`),
  `releaseListingsHeldByBuyerPaymentOffers` (`:276-285`) and
  `releaseListingsHeldByPendingPaymentTradeOffersForOfferedListing` (`:290-300`) have no
  `status = :expected` predicate.

So a `CANCELED` listing becomes `SOLD` when a stale trade offer is accepted, and becomes `ACTIVE`
when the admin cancels the offer that was holding it. `ListingServiceImpl.purchase` does guard
`isPendingTransaction()`, so the payment-confirmation path returns 400 instead of resurrecting;
the trade/offer paths do not.

**Action:**
- Make transitions conditional (e.g. `ListingDao#updateStatusIfIn(id, from, to)` or a JPQL
  `UPDATE ... WHERE status IN :allowed`) and expose a single state machine helper in the service;
  never move out of `CANCELED`/`SOLD` implicitly.
- Add `AND l.status = :expected` to the three bulk release queries.
- Cover it with model/service tests (canceled listing is not changed by accept/reject/admin-cancel).

---

## 2. Demo-breaking bugs

### 2.1 The verify form returns a 500 for a wrong or expired code

**Reported as:** “Un código vencido o incorrecto en /verify da un error 500 en vez de mostrar el
error en el formulario.”

`EmailVerificationController.verify` (`:46-70`) returns the `verify` view on failure:

```java
errors.rejectValue("otp", result == EXPIRED ? "verify.error.expiredOtp" : "verify.error.invalidOtp");
return new ModelAndView("verify");
```

but the POST handler never exposes `resendVerificationForm`, while `verify.jsp:31` binds it:

```jsp
<form:form modelAttribute="resendVerificationForm" action="${resendUrl}" method="post">
    <form:hidden path="usernameOrEmail"/>
```

Spring's `RequestContext.getBindStatus` then throws
`IllegalStateException: Neither BindingResult nor plain target object for bean name
'resendVerificationForm' available as request attribute`, which the catch-all handler turns into
the 500 page. The `GET` handler (`:35-42`) is the only place that adds the attribute. So **every**
failed verification submission 500s, independent of the OTP.

**Action:**
- Add `@ModelAttribute("resendVerificationForm") ResendVerificationForm` to the `verify` POST
  handler and prefill `usernameOrEmail` from the submitted form, exactly like the GET handler.
- Add the same attribute to any other path that renders `verify` (see 2.2).
- Reproduce with an integration/smoke check: `POST /verify` with a valid identifier and a wrong
  code must render `verify` with the error, not 500.

### 2.2 Resend verification code fails when the identifier is typed by hand

**Reported as:** “‘Resend verification code’ no reenvía nada si se completa el usuario o mail a
mano, y muestra `javax.validation.constraints.NotBlank.message` sin traducir.”

The typed identifier lives in `emailVerificationForm.usernameOrEmail` (the visible input), but the
resend button submits a **separate** form whose only identifier is a hidden field belonging to
`resendVerificationForm` (`verify.jsp:31-36`). That hidden field is only populated on `GET
/verify?email=…` (`EmailVerificationController:41`). Typing the identifier and clicking resend posts
an empty `usernameOrEmail` → `@NotBlank` (`ResendVerificationForm:14`) → the error is shown as the
raw key `javax.validation.constraints.NotBlank.message` because the bundle has no such message
(4.2). Additionally `resendVerificationCode` (`:84-87`) always redirects with `resent=true`, even
when `userService.resendVerificationEmail` returns `Optional.empty()` (unknown user or already
verified), so the page claims a mail was sent when nothing happened.

**Action:**
- Make resend use the actual typed value: either move the resend control **inside** the verify form
  with `formaction="${resendUrl}"` (both forms already use the field name `usernameOrEmail`, so the
  value binds), or sync the hidden field from the visible input on submit.
- Add the missing `NotBlank.resendVerificationForm.usernameOrEmail` key (and the sibling keys in
  4.2).
- Show a neutral message (“If the account exists and still needs verification, a new code was
  sent”) or branch on the `Optional` without leaking account existence; do not claim success
  unconditionally.
- Return the same `verify` view with `emailVerificationForm` and `resendVerificationForm` bound on
  every error path.

### 2.3 Unauthenticated page requests return 401 instead of redirecting to login

**Reported as:** “Abrir sin sesión una página que la requiere muestra un 401 en vez de llevar al
login y volver a la página pedida (Ej: el link del mail a /account/my-offers/{id}/payment).”

`CurrentUserArgumentResolver` throws `UserNotAuthenticatedException` for protected handlers, and
`GlobalExceptionHandler` (`:73-86`) renders `error/unauthorized` with 401 — never redirecting to the
login page. `WebAuthConfig` (`:77-97`) configures `formLogin` with
`defaultSuccessUrl("/", false)` (a `SavedRequestAwareAuthenticationSuccessHandler`) but the MVC
advice intercepts the exception before `ExceptionTranslationFilter` can save the request and send
the redirect. The email CTA therefore dead-ends: a logged-out recipient cannot reach the page and
lose the deep link after logging in.

**Action:**
- For navigational `GET` requests, save the current request with `HttpSessionRequestCache` and
  redirect to `/login`; keep the 401 view for non-navigational requests (file downloads, etc.).
- Verify the round-trip: clicking the mail link while logged out → login → lands back on
  `/account/my-offers/{id}/payment`.
- If you prefer to keep the advice exception-free, implement an `AuthenticationEntryPoint` and make
  sure the `AccessDeniedException`/`UserNotAuthenticatedException` handlers do not swallow it first.

### 2.4 Admin catalog fails to render with pending catalog requests

**Resolved.** The version under review used `${request.newBrand}`, but `BrandModelRequest` has no
`newBrand` property (`isNewBrand()`/`getNewBrand()` do not exist), so EL threw
`PropertyNotFoundException` only when at least one pending request row was rendered — exactly the
“does not finish loading if there are pending requests” symptom. The hotfixes `899ed154`,
`3349d22d` and `ac1478b6` replaced it with
`${request.type.name() == 'NEW_BRAND'}`. `BrandModelRequestJpaDao#getMatching` now fetch-joins
`brand`, `requester`, `subcategory.category` and `additionalRequesters`, and every property used in
`admin/catalog.jsp` exists. No action; keep a pending request in the pre-demo smoke data so this
class of EL-typo regression is visible.

---

## 3. UX / product clarity

### 3.1 Timestamps are absolute instead of relative

**Reported as:** “Las fechas deberían ser relativas (‘hace 2 horas’).”

The only displayed timestamps are absolute:
`notificationCard.tag:60` renders `notifications.timestamp` (`messages.properties:627`,
`{0,date,MM/dd/yyyy HH:mm}`), and `profile.jsp:48` renders `profile.memberSince`
(`messages.properties:230`).

**Action:**
- Add one shared formatter (JSP tag such as `paw:relativeTime`, or an EL function backed by a small
  webapp util) that renders “just now / N minutes ago / N hours ago / N days ago” with bundle
  messages in both bundles, falling back to the absolute date for older entries.
- Use it for notification timestamps; render a semantic `<time datetime="…">` for accessibility.
- Keep “member since” as an absolute date (it is a date, not a recency signal), or explicitly
  decide otherwise.

### 3.2 The purchase flow does not announce the proof-of-payment step

**Reported as:** “No queda claro que el flujo de compra requiere subir un comprobante de pago.”

`checkout.form.hint` (`checkout/index.jsp:95-97`) only says the offer stays pending until the seller
reviews it; nothing mentions the payment proof, the shipping proof, or the order of the steps. The
upload CTA appears later in “My offers” (`myOffers.jsp:44`), after acceptance.

**Action:**
- Extend the checkout hint (and the listing detail’s “Make an offer” area) into a short 3-step
  explanation: offer → seller accepts and payment is coordinated → buyer may attach proof of payment
  → seller confirms and the sale closes. Use placeholders for every dynamic value.
- Both bundles (English/Spanish), no concatenated fragments (4.1).

### 3.3 Shipping versus in-person pickup is ambiguous

**Reported as:** “No queda claro si el producto se retira en persona o se envía: se pide el
comprobante de pago incluso cuando la operación es en persona.”

The listing only exposes `acceptsShipping` as a passive banner (“This seller is willing to ship
this item” / “does not ship”, `listing/index.jsp:141`, messages `:204-205`). Nothing in checkout or
in the offer records whether this particular deal is shipped or handed over in person; the
`PENDING_PAYMENT` hints say the seller may “add shipping info if you want”
(`offer.hint.seller.PENDING_PAYMENT`), and the buyer is always offered the payment-proof upload
even when the item is picked up.

**Decision needed.** This is a product-flow decision:
- **Recommended:** give each offer/listing an explicit fulfilment mode (`SHIPPING` / `PICKUP`),
  chosen at checkout (defaulting from `acceptsShipping`), and drive the proof screens from it.
  For `PICKUP`, do not ask for a payment proof and do not offer the shipping proof; show the
  handover instructions instead.
- **Minimal alternative:** keep a single flow but make the copy explicit that the payment proof is
  optional, that pickup is coordinated in the offer chat, and that the seller confirms the sale
  either way. This does not resolve the model gap but removes the contradiction.

If a `fulfilment_mode` column is added, it needs a new Flyway migration (`V39`) plus the HSQLDB test
migration, per project rules.

---

## 4. Internationalization

### 4.1 Translated fragments are concatenated with other elements

**Reported as:** “Concatenan textos traducidos con otros elementos, lo que impide traducir bien las
frases… Esto es un error grave.”

Two concrete shapes remain:

- `admin/listings.jsp:116-119` renders `admin.listings.by` (`by` / `por`) as a standalone fragment
  and then the username inside a link, so other languages cannot reorder or inflect the sentence.
- Every `email.*.footer` (e.g. `messages_es.properties:484`,
  `email.offer.pendingPayment.footer=Recibiste este email porque hiciste una oferta en`) ends with a
  preposition and each template (`service/src/main/resources/mail/*.html:56` and similar) appends the
  linked “Swappr” and a period outside the message. The brand name and final punctuation are part of
  the sentence, not separate translatable atoms.

**Action:**
- Admin table: make the message a full sentence with a placeholder (`By {0}`) and render the whole
  message, wrapping it in the profile link (or pass the username as a message argument if a link is
  not required).
- Mail footers: make the footer one message that includes the brand (`You received this email
  because … on Swappr.`) and link the whole sentence or only the brand via a placeholder; do not
  concatenate a message + link + period.
- Sweep the JSPs/templates for other `var="…Label"` prefixes followed by dynamic content; fix them
  in the same pass. Both bundles must change together.

### 4.2 Bean-validation messages are missing for several forms

**Reported as:** the resend form shows `javax.validation.constraints.NotBlank.message`.
The same failure mode applies to other forms where a constraint has no
`<Constraint>.<modelAttribute>.<field>` key. There is no `ValidationMessages.properties` fallback in
the project, so Spring renders the literal key.

Missing keys found on `dev` (model attribute names in parentheses):

| Form (attribute) | Missing keys |
|---|---|
| `resendVerificationForm` | `NotBlank.resendVerificationForm.usernameOrEmail` |
| `createModelForm`, `editModelForm` | `NotBlank.*.name`, `Size.*.name`, `NotNull.*.brandId`, `NotNull.*.subcategoryId` |
| `createBrandForm` | `NotBlank.createBrandForm.name`, `Size.createBrandForm.name` |
| `renameBrandForm` | `NotBlank.renameBrandForm.name`, `Size.renameBrandForm.name` |
| `acceptRequestForm` | `NotNull.acceptRequestForm.type`, `NotBlank/Size.acceptRequestForm.modelName`, `Size.acceptRequestForm.newBrandName` |
| `replaceBrandForm` / `replaceModelForm` | `NotNull.*.replacementBrandId` / `replacementModelId` |
| `filterForm` (admin listings / admin users) | `Size.filterForm.query`, `Size.filterForm.username` |

**Action:**
- Add every missing key to **both** `messages.properties` and `messages_es.properties`, following
  the existing `<Constraint>.<formName>.<fieldName>` naming.
- Add a generic fallback (a `ValidationMessages.properties`/basename registered as a message source,
  or generic keys such as `NotBlank.message`) so a forgotten key degrades to a readable sentence
  instead of a Java class name.
- Optionally add a small check (script or test) that every constraint on a form field has a bundle
  key; this class of bug is cheap to prevent.

---

## 5. Architecture / performance

### 5.1 Admin authorization queries the database on every request

**Reported as:** “Chequean el rol de admin con una query en cada request en lugar de usar las
authorities de Spring Security.”

`WebPermissionService.isAdmin` (`:36-38`) delegates to `PermissionService.isAdmin` →
`UserService.isAdmin` → `UserRoleJpaDao.hasRole` (`:37`), i.e. one query per protected admin request;
`AdminRoleInterceptor` (`:33-35`) repeats it for every rendered view to fill the navbar. At the same
time `AuthUserDetailsService` (`:22-27`) already loads `Role.ADMIN` into the `Authentication`
authorities (`Role.springRoleName` → `ROLE_ADMIN`), and `AuthUserDetails` wraps the domain user.

**Action:**
- Replace `@PreAuthorize("@webPermissionService.isAdmin(authentication)")` with
  `@PreAuthorize("hasRole('ADMIN')")` on `AdminController`.
- Read `isAdmin` in `AdminRoleInterceptor` from the authenticated `AuthUserDetails` authorities (no
  service/DAO call).
- Remove the now-unused `WebPermissionService.isAdmin`, `PermissionService.isAdmin` and
  `UserService.isAdmin` (and the `hasRole` DAO path if nothing else uses it).
- Document the trade-off: authorities are a snapshot from login, so a newly granted admin role
  applies on the next login. `grantRole` only targets other users, so this is acceptable.

---

## 6. Tests

### 6.1 Success paths of the central flows are untested

**Reported as:** “Faltan tests de flujos centrales en servicios: de `OfferServiceImpl.accept` solo
se prueba que devuelva la oferta y de `AdminServiceImpl.suspendUser` solo los casos de error.”

Current state on `dev`:

- `ListingCancellationServiceImplTest` — only `NotFoundException`, `ForbiddenException` and
  `ListingNotCancelableException` cases; no successful cancel and no offer-rejection assertions.
- `OfferServiceImplTest#testAcceptReturnsOffer` (`:401`) — only asserts the returned offer.
- `AdminServiceImplTest` (`:45`, `:50`) — self-suspend and missing-user tests only.
- `OfferJpaDaoTest#rejectPendingOffers*` and the trade-offer query — no coverage of
  `includePendingPayment=true` or `rejectCancellableOffersForOfferedListing`.

**Action (no `Mockito.verify`, per project rules):**
- Service: `cancelByAdmin` rejects `PENDING` and `PENDING_PAYMENT` offers, releases offered
  listings, rejects referencing trade offers and returns the expected state; `cancel` (seller)
  rejects referencing trade offers.
- Service: `accept` returns the offer with the target listing `PENDING_TRANSACTION`, the offered
  listing `SOLD`, competing offers rejected on both listings, and the notifications dispatched.
- Service: `suspendUser` returns the suspended user and the orchestration order is observable
  through the collaborator returns; add an `unsuspendUser` success test if one exists.
- DAO: `rejectPendingOffers(includePendingPayment=true)` and
  `rejectCancellableOffersForOfferedListing` with `JdbcTestUtils`/`jdbcTemplate` assertions only,
  one DAO method per test.
- Service: the `verifyEmail` “already verified” case (1.1) — assert the result is not `ACCEPTED`
  and the user is untouched.

---

## Notes — things to avoid regressing

The verdict explicitly praised these. They are not action items; keep them intact while fixing the
items above.

- **Error handling and translated error pages.** Own `400/403/404` views plus invalid-parameter
  handling are in place (`GlobalExceptionHandler`, `error/*.jsp`, both bundles). Item 2.3 changes
  only the unauthenticated branch; keep the rest.
- **JPA migration and pagination model.** The JPA migration is correct: paginated DAOs use the
  native 1+1 model, no `FetchType.EAGER`, and proof-file metadata is projected instead of loading
  the binary. Preserve this in any new query.
- **Persistence test coverage.** Persistence tests (`*JpaDaoTest`) are considered good. Keep the
  one-method-per-test rule and the direct-SQL assertions when adding the tests from 6.1.
- **Notifications are persisted, not generated on the fly.** The decision to persist
  language-neutral `SiteNotification` keys/args and resolve them at render time was praised. Item
  3.1 only changes the timestamp rendering; do not turn notifications into a computed feed.
- **First-delivery demo issues were addressed.** The verdict states that the first-delivery demo
  issues were fixed, and the only remaining demo failure (`/admin/catalog`) was resolved by the
  hotfixes listed in 2.4.

---

## Suggested execution order

1. **1.1** and **1.2** — authentication/session correctness (grave, cheap to fix).
2. **1.3** and **1.4** — listing cancellation and state transitions (grave).
3. **2.1**, **2.2**, **2.3** — demo-breaking flows; **4.2** with 2.2.
4. **4.1** — i18n concatenation (grave).
5. **5.1** — remove the per-request admin query.
6. **3.1**, **3.2**, **3.3** — UX (3.3 first needs a product decision).
7. **6.1** — tests for everything above, before the pre-demo smoke run.

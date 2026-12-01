# Review of Sam's pull request

<!-- One comment per line: - File.ext:line What is wrong, why it matters, and what to do instead. -->

ApplyDiscount.jsx:14 `useEffect` has no dependency array, so it re-runs on every render: fetch sets `suggested`, state change triggers another render, which fetches again, infinite request loop. Add `}, [cartId]);`.
ApplyDiscount.jsx:34 `dangerouslySetInnerHTML={{ __html: message }}` renders the server message as raw HTML. Combined with DiscountsController:34 (and :42) building that message with unescaped user input, this is a stored/reflected XSS. Render `message` as plain text (`<p>{message}</p>`) or have the server return a safe/structured value, not HTML.
ApplyDiscount.jsx:16 `apply()` never checks `res.ok` and has no catch, so a failed request (400/500) fails silently with no feedback or log. Check `res.ok`, show an error message on failure, and log the error.
ApplyDiscount.jsx no loading/disabled state on the submit button, so a user can double-click and fire duplicate requests. Add an `isSubmitting` state, disable the button and show a loading indicator while the request is in flight.

DiscountsController:29 `request.Code` is concatenated directly into the SQL string: classic SQL injection. An empty/crafted code (e.g. `' OR '1'='1`) can match multiple rows; since the query uses `QuerySingleOrDefaultAsync`, more than one matching row throws an unhandled `InvalidOperationException` (500, possible stack trace leak). Use a parameterized query, e.g. `QuerySingleOrDefaultAsync<Discount>(sql, new { Code = request.Code })`.

DiscountsController:37 `request.Total` is trusted as-is from the client with no validation against the cart's real total, so a client can send any value and get `newTotal` computed from it. Recompute/validate the total server-side from the cart/order data instead of trusting the request body.

DiscountsController:38 `discount.Percent / 100` is integer division: for any `Percent` under 100 (e.g. 15) this truncates to 0, so the discount silently never applies. Cast to decimal, e.g. `discount.Percent / 100m`.
DiscountsController:34 and :42 both interpolate values straight into an HTML string (`<b>{...}</b>`) that the frontend renders via `dangerouslySetInnerHTML`. Same XSS as ApplyDiscount.jsx:34. Return plain text or structured data and stop building HTML server-side.
DiscountsController has no try/catch and no logging around the DB call or `_carts.SetTotalAsync`, so failures are silent to operators and any exception surfaces as an unhandled 500. Wrap in try/catch and log.

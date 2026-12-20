# GraphQL API Security — Working Notes
**Week 8: API Security | PortSwigger Lab: GraphQL API Vulnerabilities**

---

## 1. Finding the GraphQL Endpoint

Common paths to check first:
- `/graphql`
- `/api/graphql`
- `/graphql/v1`, `/graphql/api`
- Sometimes hidden — check JS bundles for the endpoint string, or Burp's site map after clicking through the app.

Confirm it's GraphQL by sending a basic query and checking for a JSON response shaped like `{"data": {...}}`:
```
POST /graphql
{"query":"query { __typename }"}
```
A `__typename` response confirms the endpoint is live and accepting queries.

---

## 2. Introspection

Introspection lets you ask the API to describe its own schema — every type, field, query, and mutation available.

**Full introspection query** (standard, reusable across targets):
```
POST /graphql
{"query":"query IntrospectionQuery { __schema { queryType { name } mutationType { name } types { ...FullType } } } fragment FullType on __Type { kind name fields(includeDeprecated: true) { name args { ...InputValue } type { ...TypeRef } } } fragment InputValue on __InputValue { name type { ...TypeRef } } fragment TypeRef on __Type { kind name ofType { kind name } }"}
```

**What I look for in the response:**
- Mutation names that hint at sensitive actions — `deleteUser`, `updateRole`, `resetPassword`, `addBalance`
- Fields on the `User` type that aren't shown anywhere in the UI (e.g. `isAdmin`, `internalNotes`, `passwordHash`)
- Query names that accept an ID directly (`user(id: Int)`) — candidates for BOLA/IDOR testing

**If introspection is disabled:**
The lab teaches a workaround — GraphQL still returns useful errors on malformed queries even with introspection off. Sending a deliberately invalid field name often triggers a "did you mean X?" suggestion error, leaking real field/type names one at a time. This is **field suggestion abuse** — slower, but works when introspection is locked down.

---

## 3. Bypassing Introspection Defenses (rate-limit / WAF style filters)

Some apps block the exact string `__schema` in a query. Lab technique to route around this:
- Send the introspection query as a `GET` request with query params instead of `POST` with JSON body — some filters only inspect POST bodies.
- Use **GraphQL aliases** to break up detection patterns and to query the same field multiple times with different arguments in a single request (also useful for point 5 below).

---

## 4. Exploiting Injection Points Inside GraphQL Fields

GraphQL doesn't remove classic injection risk — it just moves the injectable value into a `query` variable or argument.

Test each argument found via introspection for:
- SQL injection (`' OR 1=1--` in string args)
- NoSQL injection if the backend is Mongo-style
- Path traversal in any file/report-related argument

Because GraphQL errors are often verbose by default, injection attempts frequently return **stack traces or DB error messages directly in the response** — a strong signal even before confirming exploitability.

---

## 5. Authorization Bypass via GraphQL (the core Week 8 tie-in)

This is where GraphQL intersects directly with this week's **object property authorization** and **BOLA** topics.

**Pattern I tested:**
1. Log in as a low-privilege user, capture their JWT/session token.
2. Send a query for a resource by ID that belongs to *another* user (found the ID pattern from my own account first).
3. Check whether the API returns the other user's data despite the auth token belonging to someone else.

GraphQL is especially prone to this because a single query can request **nested objects** — e.g. asking for `order { user { email, address } }` — and the authorization check on the outer object doesn't always cascade to the nested fields. This is the GraphQL version of excessive data exposure: the resolver for the nested field trusts the parent query was already authorized.

**Mutation-level check:**
Same idea but on mutations — try calling an admin-only mutation (e.g. `updateUserRole`) with a regular user's token. If the frontend just hides the button but the backend doesn't re-check permissions, the mutation succeeds anyway. This is **broken function-level authorization**, same root cause as the REST version, just reached through a mutation instead of a POST endpoint.

---

## 6. Batching Attacks

GraphQL allows multiple operations to be sent in a single request (array of query objects). Lab use case:
- Send a login mutation **thousands of times in one batched request** to brute-force credentials or an OTP, bypassing per-request rate limiting that only counts HTTP requests, not operations inside them.
- Useful against the same OTP/reset-password flow flagged as HIGH priority in the crAPI attack surface map — batching is the GraphQL-native way to defeat naive rate limits.

---

## 7. Key Takeaways to Carry Into the Mini Assessment Report

| Technique | Maps to OWASP API risk | Applies to |
|---|---|---|
| Introspection enabled | Security misconfiguration | Any GraphQL endpoint found |
| Field suggestion leakage | Security misconfiguration | Endpoints with introspection disabled |
| Nested object over-fetch | Excessive data exposure / broken object property auth | Any query returning nested user/order objects |
| ID swap in query args | BOLA | Any query taking an ID argument |
| Unrestricted mutation access | Broken function-level authorization | Admin/privileged mutations |
| Batched request abuse | Security misconfiguration (no batching-aware rate limit) | Login, OTP, password reset |


Because HTTP is "stateless," the server forgets who you are with every single request you make.

Developers typically use one of three authentication methods:

- **1. Basic Authentication:** You take a username and password, encode it using **Base64**, and send it in the header of every single request.
    - _The Catch:_ Base64 is **just encoding, not encryption**; anyone can reverse it instantly. Therefore, it **must always be used over HTTPS** (which encrypts the connection tunnel). Basic Auth is best for internal tools or CI/CD pipelines, but should never be used for public-facing apps.

- **2. Opaque Bearer Tokens:** You log in once, and the server hands you a random string token, functioning much like a coat check stub.
    - _The Catch:_ The token means nothing on its own. Every time you make a request, the server must look up that token in a database to verify it. While this makes it incredibly easy to instantly revoke a user's access, it creates a "scaling wall"—if you have multiple servers, they all need to constantly access a shared database.

- **3. JSON Web Tokens (JWTs):** Unlike an opaque token, a JWT is like a full "passport". It contains a header, a payload (with user data), and a cryptographic signature.
    - _The Catch:_ Because the server can verify the mathematical signature instantly, it doesn't need to check a database, making JWTs incredibly fast and easy to scale across multiple servers. However, because the server doesn't store them, **JWTs cannot be easily revoked**. If a hacker steals an active JWT, they have access until it expires. To solve this, developers must use the **refresh token pattern**: issuing a short-lived access JWT (e.g., 15 minutes) alongside a long-lived, revocable opaque token (e.g., 7 days) used only to fetch new access tokens.

Finally, **five non-negotiable security rules** for implementing API authentication:

1. **Always use HTTPS:** Without it, every token and password is sent in plain text, visible to anyone.
2. **Store tokens in HTTP-only cookies:** Never store tokens in your browser's Local Storage, as malicious JavaScript (XSS attacks) can easily steal them. HTTP-only cookies with `SameSite=Strict` are heavily protected.
3. **Keep expiration times short:** This minimizes the window of risk if a token is ever compromised.
4. **Use battle-tested libraries:** Never write your own cryptography; always use standard JWT libraries to avoid dangerous edge cases.
5. **Pin your algorithm:** Explicitly define the signing algorithm your code accepts (like RS256) so attackers cannot trick the server by changing the algorithm header to "none" to bypass verification.
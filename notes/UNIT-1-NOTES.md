# Unit 1 — How the Web Works

## Learning outcomes
- Explain the client–server model.
- Describe DNS, URLs, HTTP/HTTPS, requests, responses, and browser rendering.
- Distinguish frontend, backend, and database responsibilities.

## 1. The web request cycle
1. A user enters a URL in a browser.
2. The browser resolves the domain through DNS.
3. It establishes a connection to the server (HTTPS uses TLS).
4. The browser sends an HTTP request.
5. The server processes the request and returns a response with a status code, headers, and often a body.
6. The browser parses HTML, CSS, and JavaScript and renders the page.

## 2. Important terms
- **Client:** software requesting a resource, commonly a browser.
- **Server:** software that receives requests and returns responses.
- **DNS:** maps domain names to IP addresses.
- **URL:** identifies a resource and may include scheme, host, path, query, and fragment.
- **HTTP:** request/response protocol used by the web.
- **HTTPS:** HTTP protected by TLS encryption and authentication.
- **HTML/CSS/JavaScript:** structure, presentation, and behaviour.

## 3. Common HTTP methods
| Method | Typical purpose |
|---|---|
| GET | Read a resource |
| POST | Submit data / create a resource |
| PUT | Replace a resource |
| PATCH | Partially update a resource |
| DELETE | Remove a resource |

## 4. Common status codes
- 200 OK — request succeeded.
- 201 Created — resource created.
- 301/302 — redirect.
- 400 Bad Request — invalid request.
- 401 Unauthorized — authentication required or failed.
- 403 Forbidden — request understood but access denied.
- 404 Not Found — resource not found.
- 500 Internal Server Error — server-side failure.

## 5. Browser developer tools
Use the Network panel to inspect request URLs, methods, status codes, headers, timing, and response bodies. Do not share cookies, access tokens, or private request headers.

## Quick recap
The browser is a client. DNS helps locate a server. HTTP defines the exchange. The browser then renders the returned resources.

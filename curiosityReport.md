# HTTP Security Headers: How Websites Protect Themselves Through HTTP Responses

Course: CS 329
Name: Luis Rosas
Date: 11/28/26

## 1. Topic and Personal Interest

Even though I had learned about HTTP headers and the like from classes like 260 and this one, I never really understood what they were and how they help secure a website. My knowledge of them was essentially that they were textual prerequisites at the beginning of urls barely more special than the '://' also found in urls. Maybe they were like badges that showed their official status among website reviewers and security testers with https being 'more secure' than http. I knew these rudimentary ideas coulnd't be the case so I wanted to finally understand what these strange headers truly were, what they accomplished and why they were important. I got the idea that the topic as a whole could not be tested so vaguely, so I let my research dictate what I might further probe and test as the information expanded. In the end I hoped to be able to answer most questions people might ask about http headers as well as be able to recognize patterns and best practices in public examples and even implement my own security practices in my future projects.

## 2. Research Method

### 2.1 Background Research

I first used google to research the fundamentals of HTTP and HTTPS to better understand how communication between web browsers and servers works, since my initial knowledge of HTTP security headers was limited. I looked at many different websites which all stated the same general overview about HTTP and HTTPs functionality, AWS's "What's the Difference Between HTTP and HTTPS?" being probably the most robust explanation. The information from said sites led me to understand that HTTPS isn't just a magic badge and that it actually contained information or headers that helped to keep our sites secure so I looked into many sites that explained that better, my favorite being Invicti's article, "HTTP Security Headers..." From this I became more familiar with several common HTTP security headers, including Strict-Transport-Security (HSTS), Content-Security-Policy (CSP), X-Frame-Options, X-Content-Type-Options, and Referrer-Policy. For each header, I focused on understanding what it does, what type of security risk it addresses, and how a browser uses the information provided by the server. With some more specific research and explanation from Swetrix's article, "CSP Validator: Check and Test Your Policy," I was able to figure out what to research further and then test.

### 2.2 Real-World Investigation

I chose to use Github as real-world investigative testing/research because it is a site that is frequently used for examples like this in other BYU CS classes, likely because it is accessible and a good example of a site with good security, and I also do not have to give out much personal information that way. This way I could focus on understanding and comparing its security headers without having to inspect multiple websites. I used curl in Poweshell to communicate with the Github web servers and inspect their responses, specifically, the following command:

curl.exe -I https://github.com

This allowed me to view the HTTP response headers returned by GitHub without downloading the full webpage. I examined the response for several security-related headers, including HSTS, CSP, X-Frame-Options, X-Content-Type-Options, and Referrer-Policy. This investigation helped me understand how multiple security headers can be implemented together by a real website. It also gave me a practical example to compare against the concepts I had learned during my background research.

## 3. Current State of the Art

### 3.1 What Are HTTP Security Headers?

HTTP security headers are pieces of information sent by a web server as part of an HTTP response that communicate security policies and instructions that web browsers can follow when displaying and interacting with a website. Although HTTPS encrypts and authenticates communication between a browser and a server, it does not automatically protect a website against every type of attack. Security headers provide additional protections by controlling how browsers handle resources, scripts, connections, and interactions with other websites. Different headers address different security concerns, for example, some help prevent malicious scripts from executing, while others prevent clickjacking, enforce HTTPS connections, or limit the amount of browsing information shared with other websites.

### 3.2 Common HTTP Security Headers

In my research, I focused on five commonly used security headers.

Strict-Transport-Security (HSTS)

HSTS instructs browsers to communicate with a website using HTTPS instead of HTTP. This helps protect users against attacks that attempt to downgrade an encrypted connection into an unencrypted one. The header can include a max-age value, which determines how long the browser should remember the policy. It can also include includeSubDomains, which extends the policy to subdomains.

Content-Security-Policy (CSP)

CSP allows websites to define which sources of content browsers are permitted to load or execute, which is particularly useful for reducing the risk of Cross-Site Scripting (XSS), where attackers attempt to inject malicious scripts into webpages. As an example, a website can restrict JavaScript execution to approved sources and prevent inline scripts from running; this gives browsers a policy to enforce rather than allowing all scripts by default.

X-Frame-Options

X-Frame-Options controls whether a webpage can be displayed inside a frame on another website. It helps prevent "clickjacking" attacks, where attackers disguise webpage elements to trick users into clicking something they did not intend to. Common values are DENY, which prevents framing outright, and SAMEORIGIN, which allows only framing pages from the same origin. Most new websites now user frame-ancestors however as it is more flexible.

X-Content-Type-Options

X-Content-Type-Options helps prevent MIME-type sniffing, which happens when browsers try to guess the type of content being served instead of relying on the server's declared content type. The nosniff value tells browsers to respect the declared content type instead of guessing which helps reduce risks involving incorrectly interpreted or mislabeled resources.

Referrer-Policy

Referrer-Policy controls how much information about the previous webpage is included when a browser navigates to another resource or website. This is important because URLs can sometimes contain sensitive information and so restricting the information shared with other websites can help minimize the amount or risk of personal information being shared.

### 3.3 Modern Security Practices

Modern web security relies on multiple layers of protection rather than depending on a single security header. Content Security Policy is a good example of how these protections have evolved. Developers can create more restrictive policies using specific script sources, cryptographic hashes, and nonces instead of simply allowing scripts from broad sources. Websites can also use Content-Security-Policy-Report-Only to identify/test policy violations before enforcing a new policy. Another important development is the use of additional browser security policies, such as Permissions-Policy, Cross-Origin-Opener-Policy (COOP), and Cross-Origin-Resource-Policy (CORP). These provide more control over browser features and interactions between different origins. An interesting observation from my investigation was that Github used some overlapping security headers together like X-Frame-Options and a CSP frame-ancestors directive, which could be to cover their bases as they migrate from one policy to the other. Overall, modern HTTP security is based on strategic defense and planning, where each header addresses a particular risk, and combining multiple protections helps create a safer browsing experience. Security headers do not replace the need for secure application development practices however, such as proper input validation, output encoding, and secure handling of user data.

## 4. Experiments and Practical Investigation

### 4.1 Experiment Overview

The objective of this experiment was to demonstrate how Content Security Policy (CSP) affects the execution of JavaScript in a web browser. I wanted to see whether adding a CSP response header would change how a browser handles JavaScript, even when the HTML content itself remained unchanged. To investigate this, I created a small local web server in Python with two endpoints, one that returned an HTML page without a CSP header and another that returned the same HTML page with a CSP header. 

#### Environment:

Operating system: Windows
Python version: 3.14.7
Development environment: PyCharm
Server: Python HTTP server
Server address: http://localhost:8000

### 4.2 Experiment Setup

I created this Python server using the built-in http.server module. 

```pycon
from http.server import HTTPServer, BaseHTTPRequestHandler
HTML = """
<!DOCTYPE html>
<html>
<head>
    <title>CSP Security Experiment</title>
</head>
<body>
    <h1>CSP Experiment</h1>
    <p id="result">Waiting for JavaScript...</p>
    <script>
        document.getElementById("result").innerText =
            "JavaScript successfully executed!";
        alert("The JavaScript executed!");
    </script>
</body>
</html>
"""
class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        self.send_response(200)
        self.send_header("Content-Type", "text/html")
        if self.path == "/with-csp":
            self.send_header("Content-Security-Policy", "default-src 'self'; script-src 'self'")
        self.end_headers()
        self.wfile.write(HTML.encode())
server = HTTPServer(("localhost", 8000), Handler)
print("Server running at http://localhost:8000")
server.serve_forever()
```

The server returns an HTML page containing a small JavaScript script. The HTML page displayed a message and included JavaScript that changed the message on the page and triggered a browser alert. I created two endpoints:
/without-csp: Returned the HTML page without a Content-Security-Policy header.
/with-csp: Returned the same HTML page but included a Content-Security-Policy header.
The policy used for the second endpoint was: Content-Security-Policy: default-src 'self'; script-src 'self'
The default-src 'self' directive establishes a default rule allowing resources from the same origin, while script-src 'self' specifically restricts scripts to the same origin. Because the JavaScript was written directly inside an HTML script element rather than loaded from an external source, the browser was expected to block it when the CSP policy was present.

### 4.3 Experimental Procedure

After creating the server, I ran it through PyCharm and opened both endpoints in my web browser.
Test 1: Without CSP
I navigated to: http://localhost:8000/without-csp
I observed that the JavaScript executed successfully. The page message changed to indicate that JavaScript had executed, and a browser alert appeared.

Test 2: With CSP
I navigated to: http://localhost:8000/with-csp
The page displayed the original waiting message, and no alert appeared. This indicated that the browser had blocked the inline JavaScript.

Verifying the HTTP response headers
I also used curl in Windows PowerShell to verify that the CSP header was actually being sent by the server. The commands used were:
curl.exe -sS -D - -o NUL http://localhost:8000/without-csp
curl.exe -sS -D - -o NUL http://localhost:8000/with-csp
These commands displayed the HTTP response headers while discarding the response body. The first response returned 200 OK without a CSP header. The second response also returned 200 OK, but included the following header:
Content-Security-Policy: default-src 'self'; script-src 'self'
This confirmed that the two endpoints returned different security policies.

### 4.4 Results and Observations

The experiment produced the expected results.

| Observation |  Without CSP | With CSP |
| --- | --- | --- |
| HTTP status | 200 OK | 200 OK |
| Content-Type | text/html | text/html |
| CSP header | Absent | Present |
| JavaScript executed | Yes | No |
| Browser alert appeared | Yes | No |
| Page message changed | Yes | No |


The results showed that the CSP header being included changed how the browser handled the JavaScript. Both endpoints returned the same HTML content, but only the endpoint with the CSP header prevented the inline script from executing. The curl commands also asserted that the difference in behavior was associated with the HTTP response header rather than a change to the HTML page.

### 4.5 Analysis and Limitations

This experiment demonstrated how a web server can communicate security policies through HTTP response headers and how a browser can enforce those policies. An important discovery was that the server did not remove or block the JavaScript itself, it was still included in the HTML response. Instead, the browser read the CSP header and decided that the inline script was not permitted to execute. This experiment had some limitations, namely, it used a small, lazy server and a single CSP configuration, rather than a carefully made/secured production website. It demonstrated how CSP can block inline JavaScript, but it did not simulate an actual XSS attack or prove that CSP can prevent every type of malicious script execution. Additionally, the server used Python's built-in HTTP server over a local HTTP connection. The experiment focused on CSP behavior rather than HTTPS encryption or TLS security. Despite these limitations, the experiment successfully demonstrated the practical purpose of CSP and helped connect the theoretical concepts from my research to actual browser behavior.

## 5. What I Learned

I learned a lot in my research and testing of HTTPS and security headers, like the fact that its not just a random badge given to vaguely secure websites. I now know that technically HTTPS and a sites security headers are different facets of webpage security but that work in similar ways. The HTTPS encryption was very familiar to me due to essentially implementing the algorithms in cs 312 but the various security headers were all brand new to me. I was surprised to see just how many headers there were, which means that people have been attacking and defending sites in much more depth than anyone really knows. I was also surprised to find out how much defense there was on a browser level. These defenses being placed at that level is not what I expected as I supposed that most if not all site security was manually implement on a per-production level. As mentioned, a lot of it still is and headers do not account for everything, but XSS defense for example I imagined someone would have to manually code in a production server but it seems most is taken care of with some simple headers inclusion. I am now much more confident in explaining what these are and how they work if questioned and much more interested in keeping an eye out whenever these security measures are exposed to me.

## 6. References

1. Amazon Web Services. "What's the Difference Between HTTP and HTTPS?" 
    https://aws.amazon.com/compare/the-difference-between-https-and-http/

2. Invicti.com. "HTTP security headers: An easy way to harden your web applications." 
    https://www.invicti.com/blog/web-security/http-security-headers

3. Swetrix.com. "CSP Validator: Check and Test Your Policy." 
    https://swetrix.com/blog/csp-validator

4. OWASP.org. "HTTP Security Response Headers Cheat Sheet."
    https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Headers_Cheat_Sheet.html

5. Mozilla.org. "Content Security Policy (CSP)."
    https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP

6. Python.org "http.server HTTP Servers"
    https://docs.python.org/3.14/library/http.server.html

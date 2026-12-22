# Valenfind

## Information

- Lab: [Valenfind](https://tryhackme.com/room/lafb2026e10)
- Category: Web
- Difficulty: Medium
- Description:
```text
My Dearest Hacker,

There's this new dating app called "Valenfind" that just popped up out of nowhere. I hear the creator only learned to code this year; surely this must be vibe-coded. Can you exploit it?

You can access it here: http://MACHINE_IP:5000
```

## Solution

I went to the website and registered an account. When filling out the profile, I tried the payload `<h1>Ahihi</h1>` to check if the site was vulnerable to `HTML Injection`.

![alt text](./images/1.png)

The site doesn't seem vulnerable to `HTML Injection`.

![alt text](./images/2.png)

Back on the User Profile page, I opened a random profile and passed the request through Burp Suite.

![alt text](./images/3.png)

I noticed the following traffic:

![alt text](./images/image.png)

I saw this query parameter, which looked worth testing:
```http
?layout=theme_classic.html
```

I sent the request to Burp Repeater and tried this payload:

```http
?layout=/etc/passwd
```

![alt text](./images/image-1.png)

It worked — this confirmed the site has a `Path Traversal` vulnerability.

Based on the response, I could also tell the backend is Python, likely Flask.

Next, I used this bug to look at the currently running process:

```http
?layout=/proc/self/cmdline
```

![](./images/image-2.png)

The response gave me:

```http
/usr/bin/python3/opt/Valenfind/app.py
```

So I went on to try:
```http
/opt/Valenfind/app.py
```

![alt text](./images/image-3.png)

As expected, I got the source code of app.py.

Inside this source code, I found some very valuable information:

![alt text](./images/image-4.png)

```text
ADMIN_API_KEY = "CUPID_MASTER_KEY_2024_XOXO"
```

![alt text](./images/image-5.png)

There's an endpoint `/api/admin/export_db` and a header `X-Valentine-Token`.

Using this information, I accessed that endpoint with the admin's API key.

![alt text](./images/image-6.png)

## Flag

```text
THM{v1be_c0ding_1s_n0t_my_cup_0f_t3a}
```
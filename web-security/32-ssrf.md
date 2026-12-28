[Home](../README.md) / [All topics](README.md) / Files and server

# Server-side request forgery (SSRF)

> **In plain words:** An attacker makes the server visit addresses on their behalf.

**On this page:** [What it is](#what-it-is) · [Example: an SMS feature](#example-an-sms-feature) · [Useful tool](#useful-tool) · [Lab techniques](#lab-techniques) · [Blind SSRF](#blind-ssrf) · [TryHackMe lab](#tryhackme-lab) · [Mitigation](#mitigation)

## What it is

The attacker controls an address that the server connects to. The server may then reach internal systems that are not open to the internet, or send sensitive data to an outside system. It works because internal systems often trust each other.

## Example: an SMS feature

1. The browser sends `GET /sms?server=srv3.sms.thm&msg=hello`.
2. The web server builds a new address from that input: `https://srv3.sms.thm/api/send?msg=hello`.
3. The web server calls the SMS provider and adds its secret `X-API-Key`.

If an attacker changes `server` to their own address, the web server sends them the secret key.

## Useful tool

[webhook.site](https://webhook.site) shows incoming requests. Do not send client data to it.

## Lab techniques

### 1. The server itself

1. Change the `stockApi` parameter to `http://127.0.0.1/admin`. The admin page appears.
2. Then use `http://localhost/admin/delete?username=carlos`.

### 2. Another internal system

1. Send the request to Intruder with `stockApi=http://192.168.0.1:8080/admin`.
2. Test the last number of the address from 1 to 254.
3. Use the address that returns 200 to delete `carlos`.

### 3. Blocked words or addresses

- Write `127.0.0.1` another way: `2130706433`, `017700000001` or `127.1`.
- Use your own domain name that points to `127.0.0.1`.
- Use URL encoding or different letter case.
- Use your own URL that redirects to the target. Try different redirect codes, or a change from `http:` to `https:`.

In this lab, `a` is encoded twice:

```text
http://127.1/%2561dmin
```

### 4. Not written yet

*My notes contain only the number for this item.*

### 5. Through an open redirect

The filter allows only the shop's own site, but that site has a redirect:

```text
/product/nextProduct?path=http://192.168.0.12:8080/admin/delete?username=carlos
```

## Blind SSRF

The server sends the request but does not show you the reply.

- **Detect it:** put your Collaborator address in the `Referer` header and look for a request.
- **Shellshock:** *needs revision.*

## TryHackMe lab

1. Create `server.py`, which saves incoming data to `data.html`.
2. Run it:

```bash
sudo chmod +x server.py && sudo python3 server.py
```

3. Make the target send a request to it.
4. Read `data.html` for information about the server.

Example addresses from the lab:

```text
http://hrms.thm/?url=localhost/url
http://hrms.thm/url.php?id=192.168.2.10/bigImage.jpg
```

## Mitigation

1. Validate the input and allow only known destinations.
2. Block unnecessary outgoing connections with a firewall.
3. Monitor for unusual requests.
4. Test regularly.

---

Previous: [Directory listing](31-directory-listing.md) | Next: [Insecure deserialization](33-insecure-deserialization.md)

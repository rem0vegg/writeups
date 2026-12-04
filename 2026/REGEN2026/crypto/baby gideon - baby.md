# baby gideon | baby

```
what_VmpGYVYxVXhVWGxXYkZwT1UwZG9VVlV3Wkc5VlJscDBZMGhLVGxac1NsZFpWVnByVm1zeFdGcEVXbFpXYkVwRVZrUkdZVkl4WkZsalJsWlhWakpvVFZkV1VrZGtNVVp 6VVd4V1RsSkVRVGs9_is this?
```

**Attachment:** `dist.zip`
**Author:** kavakoss

**Solution:**

When I tried to extract the attachment, it asked for a password. I went back to the description and saw what looks like a base64 string. Because the string is long, I assumed it is nested base64. After decoding it several times, I got the zip password `h3r3_15_y0uR_p455w0rdd`, then extracted the zip. There are 2 files: `secret.png` and `notes.txt`.

![](../assets/regen_32840a92e9.png)

`notes.txt`:

> a strange message was found inside an old journal, written using unfamiliar symbols.
> at first glance, it looks meaningless, as if it were never meant to be read
> however, the message is not random.
> some says the symbols come from a town where mysteries are normal,
> and secrets are always watching

Looking at the image, it looks like a cipher, so I searched Google for "gideon cipher".

![](../assets/regen_7b77ee7f72.png)

I found an article: https://gravityfalls.fandom.com/wiki/List_of_cryptograms/Episodes. It lists the ciphers from the cartoon *Gravity Falls*. After scrolling, I found a cipher whose characters match `secret.png`: **Bill's symbol substitution cipher**.

![](../assets/regen_e6ebf666d2.png)

I translated it with that cipher and got the flag.

**Flag:** `PETIR{EZCHALLCRYPTOBABY}`

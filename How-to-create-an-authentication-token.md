# Create token

1. Go to https://jwt.io/
2. Select RS512
3. Payload Data:

```
{
  "userId": "3000",
  "scope": [
    "ldap",
    "announcements",
    "edit_announcements"
  ],
  "hash": "22cn9s6lojdftra9o2dm",
  "iat": 1530628896,
  "exp": 3530929016,
  "aud": [
    "59a99d5989ef64657780879c"
  ]
}
```

**userId**: User id.

Default admin user `admin` with ID: `3000`.

**scope**: Scope needed to the route.

**hash**: Random string

**iat**: Create date time/ Unix style

**exp**: Expire date time/ Unix style

**aud**: App id leave it to 59a99d5989ef64657780879c.

For the signature use:

Public Key:

```
-----BEGIN PUBLIC KEY-----
MIICIjANBgkqhkiG9w0BAQEFAAOCAg8AMIICCgKCAgEAwowCG4hLo8Lx8xsbf6CR
9n4tzpjOE4upjLs0kkTu3QPU+p5wpzAT7ejU7Lq89iY5op5XJo1Bwbhc/P9EM8Qg
AHxglbERc8Yx4AExnQ+e1tr5mKLbsOw6NspJy4od1/CZLKYycvJtdyPa2eM2li7C
B8izy5IhcTzoGYt3dvzVljuuehWNnbMRXSWvs28D9+XQZm4L4FqWJgOz585T/aR5
s/oGwbQxyX9Q0WUvyjlZaP8h0WI+PUStdErty8UeoR0V46tmIWlyhO+lZRYSoxtb
rahwa1f0q5Vrawis/ZQgNEwcUlqeaztTC01Nha8RQHFgzW7b7I8hIz3KuybvZZ6w
uKvLBBhJmPXIEHpF7h4MVXfZ7fMjlw6s2SwoTdwmD4weWuGdJsQEfSV3AslBklFK
OA/DVGolyVMYIaKBVXjCgelADI92j6T2owDyrl7uaicl4xvaDFI+/b2qOyUP3uku
7aUys2tYLxuBnb5vt8AvXtiPHxBMyDZ1HzzDsc25BKLBasm3zouVq51GPXw8yDEg
soNfbCBMIWsgio76uzYDkNSoxWznQ3+7RLCe9Cyf5ljRk626mFgyyXaQdu2shgsa
ZJWSZ3/ASuLLr1w2gVchms9QIGqkpoNq/hIhBFdpCJfrqCrHsff5wTSNaquokAsL
ShkkdHtbzEJIKfbZpWtM4AcCAwEAAQ==
-----END PUBLIC KEY-----
```
Private Key

```
-----BEGIN RSA PRIVATE KEY-----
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
-----END RSA PRIVATE KEY-----


```
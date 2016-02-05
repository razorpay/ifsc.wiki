## Razorpay IFSC API Documentation

API server that serves Razorpay's IFSC API.
API Root is <https://ifsc.razorpay.com/>

## Routes:

|Route|Method|Response|
|-----|------|--------|
|/:ifsc|GET|JSON|

A sample response is:

```json
{
  "BANK": "KARNATAKA BANK LIMITED",
  "IFSC": "KARB0000001",
  "MICR": "NA",
  "BRANCH": "RTGS-HO",
  "ADDRESS": 2228222,
  "CONTACT": "REGD. & HEAD OFFICE, P.B.NO.599, MAHAVEER CIRCLE, KANKANADY, MANGALORE - 575002",
  "CITY": "MANGALORE",
  "DISTRICT": "DAKSHINA KANNADA",
  "STATE": "KARNATAKA"
}
```

URL: <https://ifsc.razorpay.com/KARB0000001>
You can see a permalink version of the request [here](http://hurl.eu/hurls/6793b43d7133fb7c95ebff712760421aeb2389f2/049f30f9cb9c05d3ae5b861d0d1b2ceff772231e)

For an invalid IFSC code a 404 is returned.
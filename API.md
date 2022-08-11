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
	"BRANCH": "Delhi Nagrik Sehkari Bank IMPS",
	"CENTRE": "DELHI",
	"DISTRICT": "DELHI",
	"STATE": "MAHARASHTRA",
	"ADDRESS": "720, NEAR GHANTAGHAR, SUBZI MANDI, DELHI - 110007",
	"CONTACT": "+919560344685",
	"IMPS": true,
	"CITY": "MUMBAI",
	"UPI": true,
	"MICR": "110196002",
	"RTGS": true,
	"NEFT": true,
	"SWIFT": "",
	"ISO3166": "IN-MH",
	"BANK": "Delhi Nagrik Sehkari Bank",
	"BANKCODE": "DENS",
	"IFSC": "YESB0DNB002"
}
```

URL: <https://ifsc.razorpay.com/YESB0DNB002>
You can see a permalink version of the request [here](http://hurl.eu/hurls/6793b43d7133fb7c95ebff712760421aeb2389f2/abf274cb03dd165abf2816504fb9625274b87e4c)

### Notes

- For an invalid IFSC code a 404 is returned.
- The contact field can either be a string or be `null`. It will be a [E.164](https://en.wikipedia.org/wiki/E.164) formatted number as per best-effort (ie, wherever possible).
- The MICR/SWIFT code can either be a string or `null`. If you notice an invalid string (such as `""` or `"NA"`, please file an issue).
- The API supports CORS, so you make requests directly from the frontend
- The RTGS/NEFT enablement is based on the IFSC's inclusion in RBI's NEFT/RTGS datasets
- The IMPS flag is enabled for all IFSCs by default, unless known otherwise (such as [in the case of RBI Bank](https://github.com/razorpay/ifsc/blob/master/src/patches/ifsc/no-imps-for-rbi.yml))
- The `BANK` and `BANKCODE` fields are based on sublet branches, and may not necessarily match the bank name that you were expecting.
- The UPI field is based on NPCI's UPI Live Member list.

## Field Summary

| BANK | IFSC | BRANCH | ADDRESS | CONTACT | CITY | RTGS | MICR | UPI | NEFT | IMPS
| ---|---|---|---|---|---|---|---|---|---|---|
| Bank Name | Branch IFSC | Branch Name | Branch Address | Branch Contact Details (if available) | City | (boolean) Whether branch supports RTGS| MICR Code for the Branch (nullable) | UPI enabled (bool) | NEFT enabled (bool) | IMPS enabled (bool)
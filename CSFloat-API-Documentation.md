BetterFloat uses the CSFloat's internal API for more information about listed items.

For that, BetterFloat intercepts the website's own requests. 
This is done through the browser's `window.XMLHttpRequest.prototype` object.

***

# CSFloat API

Common API base URL: `https://csfloat.com/api/`

Constructing a search string:
`?param1=val1&param2=val2`

Fetching the API (Javascript):

```javascript
/*
* Returns the response of the endpoint in JSON format
* @param endpoint example: 'v1/listings'
* @param searchString example: '?limit=30&sort_by=most_recent'
*/
async function fetchCSFloat(endpoint, searchString) {
  return await fetch(`https://csfloat.com/api/` + endpoint + searchString).then(response => response.json());
}
```

## v1/listings

#### General information

| Source | https://csfloat.com/ |
|----------|:-------------|
| Usage | common request on CSFloat's home page |

#### Request

Example request: `https://csfloat.com/api/v1/listings?limit=30&sort_by=highest_discount&min_ref_qty=10&type=buy_now&min_price=500`

| Parameter | Type | Description | 
|----------|:-------------|:------|
| limit | `number` <=30 | Maximum amount of requested listings |
| sort_by | "highest_discount" | Listing sort method |
| type | 'buy now' \| 'auction' | Types of desired listings |
| min_price | `number` | Minimum price of listings |

#### Response
| Name | Type | Example | Description | 
|----------|:-------------|:------|:------|
| created_at | `string` | `"2023-10-31T08:02:11.286404Z"` | Creation date of the listing |
| id | `string` | `"639373541527127967"` | Unique ID |
| is_seller | `boolean` | `false` | True if this is your own item |
| is_watchlisted | `boolean` | `false` | True if you watchlisted this item |

The API currently has 2 endpoints: Submit and Search Data. In order to use it, you need an API Key generated from the [DATAR Management](https://github.com/va2ron1/datar-management) and is passed through as a query string in the URL request. The API will always respond in JSON.

Note: For using the current set up, go to https://datar.online to get with API Key.

**Table of Contents**
----
1. [Submit Data](#submit-data)
2. [Search Data](#search-data)

**Submit Data**
----

* **URL:** 

   /v1/data

* **Method:** 

   `POST`
  
*  **URL Params**

   **Required:**
 
   `auth_key=[DATAR_API_KEY]`

* **Data Params**

	```javascript
	{
		"data": "Your data to submit"
	}`
	```

* **Success Response:**
    
  * **Code:** 200 <br />
    **Content:** 
    ```javascript
    { 
	    status: "OK",
		message: "Your request has been posted"
	}
	```
 
**Search Data**
----

* **URL:** 

   /v1/data

* **Method:** 

   `GET`
  
*  **URL Params**

   **Required:**
 
   `auth_key=[DATAR_API_KEY]`
   `search=Keyword`
* **Success Response:**
    
  * **Code:** 200 OK<br />
    **Content:** 
	```javascript
	{
		"status": "OK",
		"data": [
			{
				"data": "Search results..."
			}
		],
	}
	```
 
* **Error Response:**

  * **Code:** 400 BAD_REQUEST<br />
    **Content:** 
	```javascript
	{
		"status": "Bad Request",
		"data": [
			{
				"data": "Nothing has been found with your search."
			}
		],
		"message": "Nothing found"
	}
	```





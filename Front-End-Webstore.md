Für die Speicherung der Daten wird **_`Window.localStorage`_** verwendet. Für die Gliederung der Daten werden unterschiedliche **Datamodels** verwendet:
***

## Articles `KEY : MAIN_DATA_ARTICLES`
    ```
    {
		"articles":[
		  {
			 "id":0,
			 "name":"Pizza Magherita",
			 "img_url":"/pizzaimg/0.svg",
			 "thumb_img_url":"/pizzaimg/thumb/0_thumb.svg",
			 "desc":"TEXT TEXT",
			 "base_ingredients":[
				{
				   "id":0
				},
				{
				   "id":1
				}
			 ],
			 "extra_ingredients":[
				{
				   "id":2
				},
				{
				   "id":3
				}
			 ],
			 "base_price":5,
			 "tax_id":0
		  },
		  {
			 "id":1,
			 "name":"Pizza Salami",
			 "img_url":"/pizzaimg/1.svg",
			 "thumb_img_url":"/pizzaimg/thumb/1_thumb.svg",
			 "desc":"TEXT TEXT",
			 "base_ingredients":[
				{
				   "id":0
				},
				{
				   "id":1
				}
			 ],
			 "extra_ingredients":[
				{
				   "id":2
				},
				{
				   "id":3
				}
			 ],
			 "base_price":5,
			 "tax_id":0
		  },
		  {
			 "id":2,
			 "name":"Pizza Terror",
			 "img_url":"/pizzaimg/2.svg",
			 "thumb_img_url":"/pizzaimg/thumb/2_thumb.svg",
			 "desc":"TEXT TEXT",
			 "base_ingredients":[
				{
				   "id":0
				},
				{
				   "id":1
				}
			 ],
			 "extra_ingredients":[
				{
				   "id":2
				},
				{
				   "id":3
				}
			 ],
			 "base_price":5,
			 "tax_id":0
		  }
	   ]
    }
    ```
## Ingredients  `KEY : MAIN_DATA_INGREDIENTS`
    ```
    {
	"ingredients":[
		  {
			 "id":0,
			 "name":"Cheese",
			 "thumb_img_url":"/ingredientimg/thumb/thumb_1.svg",
			 "desc":"TEXT TEXT",
			 "tax_id":1
		  },
		  {
			 "id":1,
			 "name":"Garlic",
			 "thumb_img_url":"/ingredientimg/thumb/thumb_2.svg",
			 "desc":"TEXT TEXT",
			 "tax_id":1
		  },
		  {
			 "id":2,
			 "name":"Bacon",
			 "thumb_img_url":"/ingredientimg/thumb/thumb_3.svg",
			 "desc":"TEXT TEXT",
			 "tax_id":1
		  },
		  {
			 "id":3,
			 "name":"Mais",
			 "thumb_img_url":"/ingredientimg/thumb/thumb_4.svg",
			 "desc":"TEXT TEXT",
			 "tax_id":1
		  }
	   ]
    }
    ```
## Cart  `KEY : MAIN_DATA_CART`
    ```
	{
	   "articles":[
		  {
			 "id":0,
			 "article_id":1,
			 "extra_ingredients":[

			 ],
			 "amount":2
		  },
		  {
			 "id":1,
			 "article_id":0,
			 "extra_ingredients":[
				
			 ],
			 "amount":1
		  }
	   ],
	   "total_price":6.9
	}
    ```
## Payment Methods  `KEY : MAIN_DATA_PAYMENT_METHODS`
    ```
	{
	   "payment_methods":[
		  {
			 "id":0,
			 "name":"PayPal",
			 "location":"/payment/paypal"
		  },
		  {
			 "id":1,
			 "name":"Sofortüberweisung",
			 "location":"/payment/sofortueberweisung"
		  },
		  {
			 "id":2,
			 "name":"CCBill",
			 "location":"/payment/ccbill"
		  },
		  {
			 "id":3,
			 "name":"100% FREE NO VIRUS GRATIS GRATUITO 100% LEGIT DOWNLOAD NOW!",
			 "location":"/payment/free"
		  }
	   ]
	}
    ```
## Shipping Methods  `KEY : MAIN_DATA_SHIPPING_METHODS`
    ```
	{
	   "shipping_methods":[
		  {
			 "id":0,
			 "name":"Local Order"
		  },
		  {
			 "id":1,
			 "name":"Telephone Order"
		  },
		  {
			 "id":2,
			 "name":"Online Order"
		  }
	   ]
	}
    ```
## Taxes  `KEY : MAIN_DATA_TAXES`
    ```
	{
	   "taxes":[
		  {
			 "id":0,
			 "type":"VAT_Type_1",
			 "amount":0.19
		  },
		  {
			 "id":1,
			 "type":"VAT_Type_2",
			 "amount":0.07
		  }
	   ]
	}
    ```
## Taxes  `KEY : MAIN_REVISIONS`
    ```
	{
	   "articles":"0",
	   "ingredients":"0",
	   "shippingmethods":"0",
	   "paymentmethods":"0",
	   "taxes":"0"
	}
    ```
1 สร้าง project ชื่อ ShoppingAPI

2 สร้าง API Shopping

	2.1 API Search product
	2.2 API Product detail
	2.3 API Add Product
	2.4 API Shopping detail
	2.5 API Get address
	2.6 API Coupon
	2.7 API Payment

| Method  | Url |Description | Sample Valid Request Body | Sample Valid Response Body
| ------------- | ------------- |------------- |------------- |------------- |
| Get  | /api/v1/searchproduct/{product} |ค้นหา product จากชื่อ | NMD | {   "code":"00",   "message":"success",   "productLsit":[{"productid":"1","productnsme":"NMD",     "saleprice":"200",      "fullprice":"500",      "discount":"40%",      "score":"4", "picture":"C:\Users\iamoj\OneDrive\รูปภาพ\ภาพหน้าจอ\xxx.jpg"     "address":"นนทบุรี" }]}|
| Content Cell  | Content Cell  |
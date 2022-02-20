1 สร้าง project ชื่อ ShoppingAPI

2 สร้าง API Shopping (ลูกค้าสมัครสมาชิก และ login เรียบร้อยแล้ว)

	2.1 API Search product
	2.2 API Product detail
	2.3 API Add to cart
	2.4 API Shopping detail
	2.5 API Get address
	2.6 API Coupon
	2.7 API Payment

| Method  | Url |Description | Sample Valid Request Body | Sample Valid Response Body
| ------------- | ------------- |------------- |------------- |------------- |
| Get  | /api/v1/searchproduct/{product} |ค้นหา product จากชื่อ | NMD | {<br />	"code":"00",<br />   "message":"success",<br />   "productLsit":[<br />      {<br />         "productid":"1",<br />         "productnsme":"NMD",<br />         "saleprice":"200",<br />         "fullprice":"500",<br />         "discount":"40%",<br />         "score":"4",<br />         "picture":"C:\\Users\\iamoj\\OneDrive\\รูปภาพ\\ภาพหน้าจอ\\xxx.jpg",<br />         "address":"นนทบุรี"<br />      }<br />   ]<br />}|
| Get | /api/v1/getProduct/{productId}  | Show product detail | 1 | {<br />   "code":"00",<br />   "message":"success",<br />   "productid":"1",<br />   "productnsme":"NMD",<br />   "saleprice":"200",<br />   "fullprice":"500",<br />   "discount":"40%",<br />   "promotionexpirationdate":"10/10/2021",<br />   "score":"4",<br />   "pictures":[<br />      "C:\\Users\\iamoj\\OneDrive\\รูปภาพ\\1.jpg",<br />      "C:\\Users\\iamoj\\OneDrive\\รูปภาพ\\2.jpg",<br />      "C:\\Users\\iamoj\\OneDrive\\รูปภาพ\\3.jpg",<br />      "C:\\Users\\iamoj\\OneDrive\\รูปภาพ\\4.jpg"<br />   ],<br /> "storeId":"20"  ,<br /> "storename":"adidas",<br />   "ProductDetails":"ของปลอม",<br />   "size":["7","8","9","10"],<br />   "address":"นนทบุรี"<br />}|
| Post | /api/v1/addtocart | เพิ่มสินค้าในรถเข็น และลดสินค้าใน stock | {<br />   "productID":"1",<br />   "sku":"2",<br />   "username":"iamo",<br />   "totalPrice":"400",<br /> "storeId":"20"<br />  } | {<br />   "code":"00",<br />   "message":"success"<br />} |
| Get | /api/v1/get/ ShoppingDetail/{username} | แสดงรายการสินค้าที่กำลังจะซื้อ(รายการในตะกร้าสินค้า) | iamo | {<br />   "code":"00",<br />   "message":"success",<br />   "totalPrice":"400",<br />   "productLsit":[<br />      {<br />         "productid":"1",<br />         "productnsme":"NMD",<br />         "saleprice":"200",<br />         "fullprice":"500",<br />         "discount":"40%",<br />         "ProductDetails":"ของปลอม",<br />         "size":"8",<br />         "storename":"adidas",<br />         "picture":"C:\\Users\\iamoj\\OneDrive\\รูปภาพ\\xxx.jpg",<br />      }<br />   ]<br />} |
| Get | /api/v1/getaddress/{username} | ค้นหาที่อยู่ลูกค้า เพื่อใช้ในการจัดส่งและ ออกใบกำกับภาษี | iamo | {<br />   "code":"00",<br />   "message":"success",<br />   "email":"iamo.java@gmail.com",<br />   "fullname":"พงษ์ชัย บุญมี",<br />   "address":"111/222 xxxx",<br />   "ZIPCode":"11111",<br />   "district":"city",<br />   "province":"BKK",<br />   "mobile":"0812345678"<br />} |
| Post | /api/v1/coupon | คํานวณส่วนลด จาก Coupon | {"coupon":"xxxxxxx",<br />"totalPrice":"400"} | {<br />   "code":"00",<br />   "message":"success",<br />"discount":"20",<br />"newPrice":"380"<br />} |
| Post | /api/v1/payment | ยืนยันการจ่ายเงิน โดน จะ Call service จ่ายเงินด้วย รูปแบบการจ่ายเงิน เช่น บัตรเคดิต เก็บเงินปลายทา เค้าเตอร์ paypal ผ่อนชำระ line และ หักบัญชีธนาคาร  | {<br />   "paymentMethod":{<br />      "type":"scheme",<br />      "number":"4111111111111111",<br />      "expiryMonth":"03",<br />      "expiryYear":"2030",<br />      "holderName":"John Smith",<br />      "cvc":"737"<br />   },<br />   "amount":{<br />      "currency":"USD",<br />      "value":1000<br />   },<br />   "returnUrl":"https://XXXX.com/summary/123456789"<br />} | {<br />   "code":"00",<br />   "message":"success",<br />   "orderNo":"12345",<br />   "name":"John Smith",<br />   "date":"2/2/2022"<br />} |
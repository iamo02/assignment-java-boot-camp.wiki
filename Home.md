1 สร้าง project ชื่อ ShoppingAPI 
  <br />โดย Flow การทำงาน ดังนนี้  <br />
> 1.1 ลูกค้าสมัครสมาชิกและได้ login ระบบแล้ว<br />
> 1.2 ลูกค้าค้นหาสินค้า โดยระบบจะค้นหาแบบ Like เช่น %AMD% จะค้นหาชื่อสินค้าที่มีคำว่า AMD <br />
> 1.3 เมื่อลูกค้าเลือกสินค้า จะแสดงรายละเอียดสินค้าเช่น รูป ราคา size คำอธิบาย และคะแนนร้านค้า<br />
> 1.4 ลูกค้ากดเพิ่มสินค้าในตระกร้า ระบบจะ เข้าไปลดสินค้าใน stock และเพิ่มสินค้าใน ตระกร้า<br />
> 1.5 หลังจากลูกค้าเลือกสินค้าแล้ว กดที่รถเข็น service จะ แสดงรายการสินค้าที่ลูกค้าได้เลือกเข้ารถเข็นไว้และจำนวนเงินที่ต้องชำระ<br />
> 1.6 หลังจากลูดค้าตรวจสอบจำนวนเงินที่ต้องชำระและรายการสินค้าเรียบร้อยแล้ว ลูกค้ากดชำระค่าสินค้า (check out) จะไป call service getAddress เพื่อแสดงที่อยู่จัดส่ง และออกใบกำกับภาษี <br />
> 1.7 หน้า payment มีการสามารถใส่ รหัสส่วนลดได้ โดยจะมีส่วนลด 2 แบบ คือ ลดเป็นเปอร์เซ็น และ แบบ amounts ระบบจะคำนวนลดส่วนลด แล้วส่งราคาใหม่มาให้<br />
> 1.8 ลูกค้าจะสามารถเลือกว่าจะจ่ายเงินแบบบัตรเคดิดเท่านั้น <br />
> 1.9 หลังจากชำระเงินเสร็จแล้วระบบ จะ generate order number มาให้ลูกค้า <br />


2 สร้าง API Shopping

> 2.1 API Search product<br />
> 2.2 API Product detail<br />
> 2.3 API Add to cart<br />
> 2.4 API Shopping detail<br />
> 2.5 API Get address<br />
> 2.6 API Coupon<br />
> 2.7 API Payment<br />

***

| Method  | Url |Description | Sample Valid Request Body | Sample Valid Response Body
| ------------- | ------------- |------------- |------------- |------------- |
| Get  | /api/v1/searchproduct/{product} |ค้นหา product จากชื่อ | NMD | {<br />	"code":"00",<br />   "message":"success",<br />   "productLsit":[<br />      {<br />         "productid":"1",<br />         "productnsme":"NMD",<br />         "saleprice":"200",<br />         "fullprice":"500",<br />         "discount":"40%",<br />         "score":"4",<br />         "picture":"C:\\Users\\iamoj\\OneDrive\\รูปภาพ\\ภาพหน้าจอ\\xxx.jpg",<br />         "address":"นนทบุรี"<br />      }<br />   ]<br />}|
| Get | /api/v1/getProduct/{productId}  | Show product detail | 1 | {<br />   "code":"00",<br />   "message":"success",<br />   "productid":"1",<br />   "productnsme":"NMD",<br />   "saleprice":"200",<br />   "fullprice":"500",<br />   "discount":"40%",<br />   "promotionexpirationdate":"10/10/2021",<br />   "score":"4",<br />   "pictures":[<br />      "C:\\Users\\iamoj\\OneDrive\\รูปภาพ\\1.jpg",<br />      "C:\\Users\\iamoj\\OneDrive\\รูปภาพ\\2.jpg",<br />      "C:\\Users\\iamoj\\OneDrive\\รูปภาพ\\3.jpg",<br />      "C:\\Users\\iamoj\\OneDrive\\รูปภาพ\\4.jpg"<br />   ],<br /> "storeId":"20"  ,<br /> "storename":"adidas",<br />   "ProductDetails":"ของปลอม",<br />   "size":["7","8","9","10"],<br />   "address":"นนทบุรี"<br />}|
| Post | /api/v1/addtocart | เพิ่มสินค้าในรถเข็น และลดสินค้าใน stock | {<br />   "productID":"1",<br />   "sku":"2",<br />   "username":"iamo",<br />   "totalPrice":"400",<br /> "storeId":"20"<br />  } | {<br />   "code":"00",<br />   "message":"success"<br />} |
| Get | /api/v1/get/ ShoppingDetail/{username} | แสดงรายการสินค้าที่กำลังจะซื้อ(รายการในตะกร้าสินค้า) | iamo | {<br />   "code":"00",<br />   "message":"success",<br />   "totalPrice":"400",<br />   "productLsit":[<br />      {<br />         "productid":"1",<br />         "productnsme":"NMD",<br />         "saleprice":"200",<br />         "fullprice":"500",<br />         "discount":"40%",<br />         "ProductDetails":"ของปลอม",<br />         "size":"8",<br />         "storename":"adidas",<br />         "picture":"C:\\Users\\iamoj\\OneDrive\\รูปภาพ\\xxx.jpg",<br />      }<br />   ]<br />} |
| Get | /api/v1/getaddress/{username} | ค้นหาที่อยู่ลูกค้า เพื่อใช้ในการจัดส่งและ ออกใบกำกับภาษี | iamo | {<br />   "code":"00",<br />   "message":"success",<br />   "email":"iamo.java@gmail.com",<br />   "fullname":"พงษ์ชัย บุญมี",<br />   "address":"111/222 xxxx",<br />   "ZIPCode":"11111",<br />   "district":"city",<br />   "province":"BKK",<br />   "mobile":"0812345678"<br />} |
| Post | /api/v1/coupon | คํานวณส่วนลด จาก Coupon | {"coupon":"xxxxxxx",<br />"totalPrice":"400"} | {<br />   "code":"00",<br />   "message":"success",<br />"discount":"20",<br />"newPrice":"380"<br />} |
| Post | /api/v1/payment | ยืนยันการจ่ายเงิน โดน จะ Call service จ่ายเงินด้วย รูปแบบการจ่ายเงิน บัตรเคดิต | {<br />   "paymentMethod":{<br />      "type":"scheme",<br />      "number":"4111111111111111",<br />      "expiryMonth":"03",<br />      "expiryYear":"2030",<br />      "holderName":"John Smith",<br />      "cvc":"737"<br />   },<br />   "amount":{<br />      "currency":"USD",<br />      "value":1000<br />   },<br />   "returnUrl":"https://XXXX.com/summary/123456789"<br />} | {<br />   "code":"00",<br />   "message":"success",<br />   "orderNo":"12345",<br />   "name":"John Smith",<br />   "date":"2/2/2022"<br />} |
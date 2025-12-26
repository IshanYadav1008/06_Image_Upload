#                              Applying JWT Token 
#                              ==================

* Previous Project "05_Applied_JWT_Token" To be coutinue......

* Ab hum apne '05_Applied_JWT_Token' project ko continue rkte
  hue es project mai new functionality add krenge:

* Es project mai hum JWT Token ko implement krenge:

================================================================================

1. Lekin hmara ye project bhi filhal yhi "05_Applied_JWT_Token"
   project hai mtlb same hai kyuki humne copy kiya hai bas naam hi toh 
   folder ka change kr diya hai usse project thodi naa change ho jayega.

  Agr hum apne es project mai koi change krke ise deploy krenge toh ye GITHUB 
  pr same es '05_Applied_JWT_Token' waali repo mai push ho jayega.

  Lekin hum aisa nhi chahte hume ise alg se push krna hai.

* Toh iske liye sbse pehle hume es project mai se '.git' folder ko hatana pdega
  kyuki abhi .git folder same hai, es project k liye hume new .git folder banana 
  hai toh pehle old waale ko remove krna padega.

  Toh uski command hai:

Command:
--------

=> rm -rf .git

=> git status

fatal: not a git repository (or any of the parent directories): .git

* Toh ab .git folder hat gaya hai yaani ab ye git repo nhi hai toh hum ab ise 
  starting se ek new git repo banayenge.

<------------------------------------------------------------------------------>

* Ab hum apne es project ki git repo banayenge:

Commands:
---------

=> git init

=> git status

================================================================================

2. Lekin hume apne es project ke liye new DB chyiae toh uske liye ab hum
   kya krenge:

   .env file mai jayenge.

=> .env  // Or isme last mai ye name ('06_Image_Upload') add kr 
            denge.

# URL of Local MongoDB Server
MONGODB_URL_LOCAL = mongodb://localhost:27017/06_Image_Upload

================================================================================

#                                Image Upload:
                                ===============

3. Image data ko POSTMAN se bhejne ke liye hum use krenge 'form-data':

POSTMAN:  GET => URL => Body => form-data
--------

* Toh yha hume option milta hai form mai ki hum 'text-data' bje rhe hai yaa 
  'image-data' bhej rhe hai.

--------------------------------------------------------------------------------

* Toh 'img-data' ko as request send krne ke liye hum use krte hai 'form-data'.
  Isko hum 'multi-part form-data' bhi bolte hai.

POSTMAN: 
-------

=> GET => URL => Body => form-data => 

key          text             value
---          ----             -----

name         text             ishan

photo        file             select file ( Toh hmre local mai jo bhi image file
                                            present hai use hum select kr lenge.
                                            Uske baad us image ko upload karna 
                                            hai. )

* Ab jab humne es image file ko upload kiya toh iske paas binary data aa gya.
  Or jab ye file send hogi toh binary format mai send hogi. 

--------------------------------------------------------------------------------

=> Goto => Headers => 

key                  Value
---                  -----
Content-Type         multipart/form-data; boundary=<calculated when request is sent>

Toh ye apne aap ho gya 'multipart/form-data;'. kyu ? Kyuki hum 'Body' jo bhej
rhe hai vo 'form-data' ke format mai bhej rhe hai.

form-data ki jo capability hai ki vo image ko bhi attach krke sath mai bhej 
sakta hai.

NOTE: Summary yahi hai ki jo image hai usko binary data mai send karne ke liye
      multipart form data, content type ka hi use karte hai.

================================================================================

#                           Using Multer For Image Upload:
                            ==============================

4. Ab hum 'multer' ke through database mai data ko store karna seekhenge:

   Like: Image data ko save karna.

                                Installing Multer
                                -----------------

Command:
--------
npm i multer
   
* Ab hum 'userRoutes.js' file mai jayenge or multer ko "require" krenge:

userRoutes.js file code:
------------------------
const multer = require('multer');

--------------------------------------------------------------------------------

* humne multer ko install kr liya hai, ab hum ise configure karna seekhenge:

  Hum kya krenge ki jo image files hongi unhe database mai naa save krte hue
  apne project ki root directory mai ek folder bna kr store kr lenge.

* Toh ab hum ek folder bnate hai:

=> new folder => uploads  

Ab hum chaah rhe hai ki es folder mai saari image files aa jaaye or uske liye
hume pehle multer ko hi instructions dene padenge.

* Ab multer ko instructions kaise dete hai ? Toh multer ko sbse pehle storage
  ka instruction dena padta hai ki hum yaha pr image files ko store karna chaa
  rhe hai.

================================================================================

5. Ab multer ko apply karne ke 2-Tarike hai:

🔥 Dono Tarike ka Core Difference
---------------------------------

Tum 2 tarike se multer use kar sakte ho:

1️⃣ Disk Storage   (pehle wala)

2️⃣ Memory Storage (abhi wala)

* Abhi hum 2nd wala tarika use kar rahe hai. 

* 1st waale tarike mai hume 'multer.js' file ban kr usme code likh 
  kr export karna pdta hai or fir hum use apne route mai use kar 
  lete hai.

--------------------------------------------------------------------------------

* Ab hum isko test karte hai:

POSTMAN:
--------

=> POST => http://localhost:3000/user/signup => Body => form-data

key                              value
---                              -----

name               Text          ishan
age                Text          27
mobile             Text          1234567890
email              Text          ishan@test.com
address            Text          xyz street
username           Text          ishan
password           Text          12345
photo              File          select photo

=> Send

JSON:
-----
{
    "response": {
        "name": "Ishan",
        "age": 27,
        "mobile": "1234567890",
        "email": "ishan@multer.com",
        "address": "xyz street",
        "username": "ishan",
        "password": "$2b$10$4qecuntG4UQufm8fQ8e.jO/mWNnibF157DuC/Jp/ncjXaInBor6EO",
        "photo": "Ise photo ki details show hogi",
        "__v": 0
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY5NGUxZDRjMWQyMmY2Y2U5NWRlYjQwMSIsInVzZXJuYW1lIjoiaXNoYW4iLCJpYXQiOjE3NjY3MjY5ODh9.UAe1iiYSjHTpM6UJ3WYrkJeS6pV05iU1kR8PX_YCHHw",
    "message": "Signup successful"
}

* Ab hum apna uploads folder open karke dekhenge toh hume upload ki hui image file
  show ho jayegi.

  Or image save hone ka format kya hai ? Jo humne diya tha: "Timestamp-image.jpg".

================================================================================

6. Ab GITHUB pr jaa kr new repo create krenge:

Ab local git repo ko remote se kaise connect kare ??

jaise GitHub se kyuki hume hmara code ab online kahi par rakhna 
hai or uske liye GitHub ek free hoisting service provide krta 
hai code ko save or manage karne ke liye:
   
STEPS:
------
=> google => github => signin => email
                                 password

* Ab hum ek new repo banayenge:
-------------------------------

=> new repository => Repository name => 06_Image_Upload.git 

=> public => create repository

Command:
--------
git remote add origin https://github.com/IshanYadav1008/06_Image_Upload.git

* Ab hmri local repo, remote repo se connect ho chuki hai.

================================================================================

* Ab hum apni local repo ko push krenge:

Commands:
---------

=> git status

=> git add .

=> git commit -m "Applied Image Upload"

=> git push origin master
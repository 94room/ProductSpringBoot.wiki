프로젝트 구현 화면 입니다.

1. Get full list of products ( http://localhost: 9090/api/v1/products)

(1)
![GetFullList(1)](https://user-images.githubusercontent.com/58614645/85842649-fe92ab80-b7da-11ea-8efb-3dd36415c94c.PNG)

(2)
![GetFullList(2)](https://user-images.githubusercontent.com/58614645/85842907-60531580-b7db-11ea-8398-3b0791b1003d.PNG)

(3)
![GetFullList(3)](https://user-images.githubusercontent.com/58614645/85842986-7b258a00-b7db-11ea-8d85-3d8546e02b8c.PNG)




2. Get details of products with id ( http://localhost:8080/api/v1/products/{id} )

(1)
![GetDetailWithNum(1)](https://user-images.githubusercontent.com/58614645/85843999-04898c00-b7dd-11ea-8f2e-1a535a1c6c06.PNG)


(2)
![GetDetailWithNum(2)](https://user-images.githubusercontent.com/58614645/85844038-110de480-b7dd-11ea-9bd3-9d6f46022e45.PNG)




3.Fetch all products of a category: ( http://localhost:9090/api/v1/products/category/{category} )

(1)
![FetchCategory(1)](https://user-images.githubusercontent.com/58614645/85844188-46b2cd80-b7dd-11ea-84d6-15143398f0af.PNG)



4.Update (PUT): modify values of product with id=N (PUT http://localhost: 9090/api/v1/products/{id})

(1) Before
![Update_Before(1)](https://user-images.githubusercontent.com/58614645/85844411-a9a46480-b7dd-11ea-98cb-bcfacc9e7547.PNG)


(2) After UPDATE
![Update_After](https://user-images.githubusercontent.com/58614645/85844482-c2147f00-b7dd-11ea-97a0-4a49eab62ad4.PNG)




5.Delete (DELETE): delete product with id=N ( DELETE http://localhost:9090/api/v1/products/{id} )

(1)
![Delete(1)](https://user-images.githubusercontent.com/58614645/85844578-e8d2b580-b7dd-11ea-9c81-5347aa604e36.PNG)


(2)
![Delete(2)](https://user-images.githubusercontent.com/58614645/85844588-eec89680-b7dd-11ea-99e8-2fe95eb912bf.PNG)

6. Create/Add(POST): create new product

![CreateItem](https://user-images.githubusercontent.com/58614645/85844714-22a3bc00-b7de-11ea-9090-61ffbac659fd.PNG)


////

Spring Boot의 actuator를 활용하여 Products REST API에 대한 URL Mapping 정보를 캡쳐

![ProductRestAPI](https://user-images.githubusercontent.com/58614645/85844878-60a0e000-b7de-11ea-874a-bceac975bfc4.PNG)



이상입니다. 감사합니다. 




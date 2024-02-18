```plantuml
@startuml
left to right direction
skinparam packageStyle rect

actor User as User
actor Admin as Admin

rectangle "Use Case" {
  (View Products) as ViewProducts
  (Add to Cart) as AddToCart
  (Checkout) as Checkout
  (Add Product) as AddProduct
  (Edit Product) as EditProduct
  (Delete Product) as DeleteProduct
}

User --> ViewProducts
User --> AddToCart
User --> Checkout

Admin --> AddProduct
Admin --> EditProduct
Admin --> DeleteProduct
@enduml
```
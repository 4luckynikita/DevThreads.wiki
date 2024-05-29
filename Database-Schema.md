## Image
![dbdiagram.io Schema](https://res.cloudinary.com/dkxfjbynk/image/upload/v1716986043/Screenshot_2024-05-29_at_5.33.45_AM_pzajs7.png)
## Raw dbdiagam.io code:
```
Table Users {
  id integer [primary key]
  username varchar
  first_name varchar(25)
  last_name varchar(25)
  address varchar(255)
  city varchar(25)
  state varchar(2)
  zipcode varchar(5)
  phone integer
  is_employee boolean
  created_at datetime
  updated_at datetime
}

Table Items {
  id integer [primary key]
  name varchar(25)
  type varchat(25)
  description varchar(25)
  price integer
  in_stock integer
  created_at datetime
  updated_at datetime
}

table CartItems {
  id integer [primary key]
  item_id integer
  user_id integer
  created_at datetime
  updated_at datetime
}

table Orders {
  id integer [primary key]
  user_id integer
  total integer
  status varchar(25)
  delivery_date varchar(25)
  created_at datetime
  updated_at datetime
}

table OrderItems {
  id integer [primary key]
  order_id integer
  item_id integer
  created_at datetime
  updated_at datetime
}

table Distributors {
  id integer [primary key]
  user_id integer
  address varchar(25)
  city varchar(25)
  state varchar(2)
  zipcode varchar(5)
  phone integer
  created_at datetime
  updated_at datetime
}

Ref: CartItems.item_id > Items.id
Ref: CartItems.user_id > Users.id
Ref: Orders.user_id > Users.id
Ref: OrderItems.order_id > Orders.id
Ref: OrderItems.item_id > Items.id
Ref: Distributors.user_id > Users.id
```
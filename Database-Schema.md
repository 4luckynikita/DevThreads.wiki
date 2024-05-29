# Database Schema
## Image
![dbdiagram.io Schema](https://res.cloudinary.com/dkxfjbynk/image/upload/v1716972483/Screenshot_2024-05-29_at_1.47.53_AM_vpgh11.png)
## Raw dbdiagam.io code:
```

Table Users {
  id integer [primary key]
  username varchar
  first_name varchar(25)
  last_name varchar(25)
  address varchar(255)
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

table Order {
  id integer [primary key]
  user_id integer
  total integer
  status varchar(25)
  delivery_date varchar(25)
  created_at datetime
  updated_at datetime
}

table OrderItem {
  id integer [primary key]
  order_id integer
  item_id integer
  created_at datetime
  updated_at datetime
}

Ref: CartItems.item_id > Items.id
Ref: CartItems.user_id > Users.id
Ref: Order.user_id > Users.id
Ref: OrderItem.order_id > Order.id
Ref: OrderItem.item_id > Items.id
```
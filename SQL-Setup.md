# Setup
1. Use MySQl Local host: jdbc:mysql://localhost:3306
2. Create a user with the following credentials: User name: root, Password:OurPassword123
3. generate the script below


# MySQL script

CREATE DATABASE project; #run this line only once

use project;

DROP TABLE IF EXISTS customer_invoice;

DROP TABLE IF EXISTS customer_order;

DROP TABLE IF EXISTS purchase_order;

DROP TABLE IF EXISTS item;

DROP TABLE IF EXISTS vendor;

DROP TABLE IF EXISTS customer;

DROP TABLE IF EXISTS users;

CREATE TABLE `project`.`users` (
`last_name` VARCHAR(15) NOT NULL,
  `first_name` VARCHAR(15) NOT NULL,
  `ID` int NOT NULL auto_increment,
  `password` VARCHAR(16),
  `role` ENUM('OWNER', 'ADMIN', 'INVENTORY_MANAGER', 'SALES_PERSON', 'PURCHASER', 'ACCOUNTANT') NOT NULL,
  PRIMARY KEY (`ID`),
  UNIQUE INDEX `ID_UNIQUE` (`ID` ASC) VISIBLE)
  ENGINE = InnoDB
AUTO_INCREMENT = 1;


CREATE TABLE `project`.`customer` (
  `ID` INT NOT NULL AUTO_INCREMENT,
  `company_name` VARCHAR(20) NOT NULL,
  `street_adress` VARCHAR(20),
  `city` VARCHAR(20),
  `state` VARCHAR(2),
  `phone` VARCHAR(15),
  `balance` DOUBLE NULL DEFAULT 0,
  `last_paid_amount` DOUBLE NULL DEFAULT 0,
  `last_order_date` DATE NULL DEFAULT NULL,
  PRIMARY KEY (`ID`),
  UNIQUE INDEX `ID_UNIQUE` (`ID` ASC) VISIBLE,
  UNIQUE INDEX `company_name_UNIQUE` (`company_name` ASC) VISIBLE,
  UNIQUE INDEX `street_adress_UNIQUE` (`street_adress` ASC) VISIBLE)
  ENGINE = InnoDB
AUTO_INCREMENT = 1;


CREATE TABLE `project`.`vendor` (
  `ID` INT NOT NULL AUTO_INCREMENT,
  `company_name` VARCHAR(20) ,
  `street_address` VARCHAR(20),
  `city` VARCHAR(20),
  `state` VARCHAR(2) ,
  `phone` VARCHAR(15),
  `balance` DOUBLE NULL DEFAULT 0,
  `last_paid_amount` DOUBLE NULL DEFAULT 0,
  `last_order_date` DATE NULL DEFAULT NULL,
  `seasonal_discount_start` DATE NULL,
  PRIMARY KEY (`ID`),
  UNIQUE INDEX `ID_UNIQUE` (`ID` ASC) VISIBLE,
  UNIQUE INDEX `company_name_UNIQUE` (`company_name` ASC) VISIBLE,
  UNIQUE INDEX `street_address_UNIQUE` (`street_address` ASC) VISIBLE)
ENGINE = InnoDB
AUTO_INCREMENT = 1;


CREATE TABLE `project`.`item` (
  `ID` INT NOT NULL AUTO_INCREMENT,
  `name` VARCHAR(20),
  `vendor_id` INT,
  `selling_price` DOUBLE,
  `category` ENUM('VEGETABLES', 'FRUITS', 'NUTS', 'DAIRY', 'MEAT', 'SNACKS', 'SODA', 'JUICE', 'BAKERY') NULL,
  `expiration` DATE NULL,
  `purchase_price` DOUBLE NULL,
  `measurment_unit` ENUM('POUND', 'GALLON', 'DOZEN', 'OZ', 'EACH') NULL,
  `quantity_available` DOUBLE NULL,
  PRIMARY KEY (`ID`),
  UNIQUE INDEX `ID_UNIQUE` (`ID` ASC) VISIBLE,
  UNIQUE INDEX `name_UNIQUE` (`name` ASC) VISIBLE,
  INDEX `ID_idx` (`vendor_id` ASC) VISIBLE,
  CONSTRAINT `ID`
    FOREIGN KEY (`vendor_id`)
    REFERENCES `project`.`vendor` (`ID`))
ENGINE = InnoDB
AUTO_INCREMENT = 0;


CREATE TABLE `project`.`purchase_order` (
  `ID` INT NOT NULL AUTO_INCREMENT,
  `vendor_id` INT,
  `need_by` DATE,
  `item_id` INT,
  `quantity` DOUBLE,
  `subtotal` DOUBLE,
  `final_total` DOUBLE,
constraint pk_purchaseOrders primary key(ID, vendor_id))
ENGINE = InnoDB
AUTO_INCREMENT = 1;


CREATE TABLE `project`.`customer_order` (
  `ID` INT NOT NULL AUTO_INCREMENT,
  `customer_id` INT ,
  `item_id` INT ,
  `need_by` DATE ,
  `order_date` DATE ,
  `quantity` DOUBLE ,
  `subtotal` DOUBLE,
  `final_total` DOUBLE ,
 constraint pk_customerOrder PRIMARY KEY (ID, item_id))
ENGINE = InnoDB
AUTO_INCREMENT = 1;


CREATE TABLE `project`.`customer_invoice` (
  `ID` INT NOT NULL,
  `customer_order_id` INT,
  `date` DATE,
  PRIMARY KEY (`ID`),
  UNIQUE INDEX `ID_UNIQUE` (`ID` ASC) VISIBLE,
  INDEX `invoice_customer_order_id_idx` (`customer_order_id` ASC) VISIBLE,
  CONSTRAINT `invoice_customer_order_id`
    FOREIGN KEY (`customer_order_id`)
    REFERENCES `project`.`customer_order` (`ID`))
ENGINE = InnoDB
AUTO_INCREMENT = 1;

insert into users(last_name, first_name, password, role) values ("adam", "adams", "123abc", "ADMIN");

insert into users(last_name, first_name, password, role) values ("scott", "smith", "123abc", "OWNER");

insert into users(last_name, first_name, password, role) values ("sarah", "hernandez", "123abc", "INVENTORY_MANAGER");

insert into users(last_name, first_name, password, role) values ("bill", "bills", "123abc", "SALES_PERSON");

insert into users(last_name, first_name, password, role) values ("sophie", "lewis", "123abc", "PURCHASER");

insert into users(last_name, first_name, password, role) values ("mark", "jones", "123abc", "ACCOUNTANT");

insert into customer(company_name, street_adress, city, state, phone, balance, last_paid_amount, last_order_date) values ("USA reasl estate", "123 Estate rd", "housville", "PA", "(111) 222-333", 500, 200, "2022-12-01");

insert into customer(company_name, street_adress, city, state, phone, balance, last_paid_amount, last_order_date) values ("Best Buy", "44 Best st", "Bestfield", "VA", "(333) 444-5555", 1200, 50.55, "2022-12-4");


Insert into vendor(company_name,street_address, city, state, phone, balance, last_paid_amount, last_order_date, seasonal_discount_start)
values ("USA Floarals", "666 Floral rd", "Flowerfield", "VA", "(444) 222 5555", 700, 100, "2021-04-04", "2022-06-06");

Insert into vendor(company_name,street_address, city, state, phone, balance, last_paid_amount, last_order_date, seasonal_discount_start)
values ("Yummy produce", "666 Fruits rd", "Orangefield", "MI", "(222) 999-5555", 1490, 130, "2021-09-04", "2022-12-08");

Insert into item(name, vendor_id, selling_price,expiration, purchase_price, measurment_unit, quantity_available) 
values("Rose", 1, 1, "2022-12-15",0.50,"EACH", 700);

Insert into item(name, vendor_id, selling_price,expiration, purchase_price, measurment_unit, quantity_available) 
values("Lilac", 1, 4, "2022-12-15",2,"EACH", 75);

Insert into item(name, vendor_id, selling_price,expiration, purchase_price, measurment_unit, quantity_available) 
values("Lavender", 1, 3, "2022-12-15",1.5,"EACH", 500);

Insert into item(name, vendor_id, selling_price,expiration, purchase_price, measurment_unit, quantity_available) 
values("Daisy", 1, 5, "2022-12-15",3,"EACH", 500);

Insert into item(name, vendor_id, selling_price,expiration, purchase_price, measurment_unit, quantity_available) 
values("Jasmine", 1, 7.5, "2022-12-15",5,"EACH", 30);


Insert into item(name, vendor_id, selling_price,expiration, purchase_price, measurment_unit, quantity_available) 
values("Lotus", 1, 10, "2022-12-8",7,"EACH", 30);

Insert into item(name, vendor_id, selling_price,expiration, purchase_price, measurment_unit, quantity_available) 
values("Greenery", 1, 10, "2022-12-8",7,"EACH", 30);




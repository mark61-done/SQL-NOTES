
                                                                             INTRODUCTION TO SQL
(Database)
=>A database is a structured collection of data.


(Types of Database)
1.Relational database
2.Non-Relational database

            RELATIONAL DATABASE
=>Data are stored in related tables (rows and columns)
=>Example of relational database -PSQL,MySQL,sqlite,Oracle,SQL server.

            NON-RELATIONAL DATABASE
=>This is a flexible data models not just tables
=>Example of non-relational database -MongoDb,Casandra,Redis,Hbase
                                 

                                      RELATIONAL DATABASE

=>Structured Query Language
=>Query-> Used for keywords used to interact with a database.

                          KEY CONCEPT TO UNDERSTAND IN DATABASE

                          1. ERD (Entity Relationship Diagram)
                          2. QUERIES


1.Branch(parent)
2.customers(pr to orders,child of users)
3.Department(pr to employees,child of branch)
4.Oders(pr to orderdetails,shipment,payment,deliveries child of customers,employees)
5.products(pr to orderdetails, child,vendors,categories)
6.Vendors(pr to product)
7.Shipment(child of orders)
8.category(pr to products)
9.Reviews(Child of orderdetails)
10.Orderdetails(child of orders,products,parent of reviews)
11.payment(child of orders)
12.Deliveries(child of orders,pickup station)
13.users(parent to customers,vendors)
14.Employees(pr to orders, child to department)
15.Stores(child of branch and parent to pickup station)
16.pickup station(child of stores and parent of deliveries)

                                        
                           			RELATIONSHIP
=>This is how entities are related to one another

                     Types Of Relationships
1.One to one relationship => this is where one record in table A is related to only one record in child table.
2.One to Many relationship => this is where one record in the parents table is related to multiple records in the childs table.
3.Many to Many relationship => this is where many records in the parents table is related to many records in the childs table.

                      PRIMARY AND FOREIGN KEY
=>Primary key is a column in every table used to uniqely identify a row.
=>A foreign key is a column in every childs table and its also the primary key in the parents table.

                      QUERIES
=>QUeries - Used to interact with SQL Database
      CRUD
-Create
-Read
-Update
-Delete


                      Read    
=>We use the keyword select followed by the columns you want to display then the FROM keyword then the table name.
=>select * from customers;
 
                     Condition
=>Where clause
=>Used to write conditions in a query
=>select * from tablename where condition;

=>Displaying customers from brasil
-select * from customers where country='brasil';

=>When we have more than one condition we use and/or.
=>when using and both conditions should be true.
=>if we use or atleast one condition should be true.
Example- select * from customers where country='brasil' or country='uk'; - This means we want to display all customers coming from either of the two countries.
          select * from customers where country='brasil' and country='uk'; - This means we want to display all customers coming from both countries.

                   Between/Not between (range)
=>Between is used in conditions to specify a range
=>select * from tablename where columnname between x and y;
=>select * from tablename where columnname between x and y;

                   Like/Not like
=>Like works with wildcards(%,_).
=>% means single,multiple or none characters.
=>_ means single characters.
Example - select * from tablename where columnname like '%a'; - this will return products ending with a.
Example2 - select * from tablename where columnname like '%a%'; - this will return products with a.
Example3 - select * from tablename where columnname like 'a%'; - this will return products starting with a.
Example4 - select * from tablename where columnname like 'a%a'; - this will return products starting and ending with a.

                Assignment
select * from customers where country='brazil' or country='italy';
select * from customers where customername like '%son%';
select * from oders where orderdate like '10/%/1996'
select * from products where price > 25;


                ORDERBY
=>Is a key word used to sort or arrange results using a specific column.
                 syntax
select * from table_name oder by column_name ASC/DESC;

                COUNT()=>returns a number
=>Counts the number of rows
             syntax
select count(*) from table_name;
select count(*) from products where price > 25;
select count(productid) from products where price > 25;

               GROUPBY
=>Is used to group rows that have the same values.
=>Mostly used with aggregate function (sum,count,range)
              syntax
select column_name,count(*) from table_name group by column_name;
select productid,count(*) from oderdetails group by productid;

               TASK
=>Display how many products for each category in ascending order.
=>Find the total oders shipped by each of the 3 shippers in decending order.
=>Display how many orders for each employee in ascending order.
=>Display how many products for each supplier in descending order.
=>Read on sum and joins.        

               ANSWERS
=>select categoryid, count(*) from products group by categoryid order by count(*) ASC;
=>select shippersid, count(*) from orders group by shippersid order by count(*) DESC;
=>select employeeid, count(*) from orders group by employeeid order by count(*) ASC;
=>select supplierid, count(*) from products group by supplierid order by count(*) DES;

              SUM()=>returns a number
=>Used to add numeric columns
        syntax
=>select orderid, sum(quantity) as total_quantity  from orderdetails group by orderid order by sum(quantity) desc;

               JOINS
=>Used to combine data or join tables
=>You can never join tables that are not related
               syntax
=>select * from table1 join table2 on table1.common_column=table2.common_column

  x(parent)        y(child)
     id(pk)          id(pk)
                     xid(fk)
select * from x join y on x.id = y.xid


              TYPES OF JOINS
1.Inner join
2.Left join
3.right join
4.Full join

             Inner Join
=>Joins related tables and returns similar data in the two tables
            syntax
=>select * from table1 inner join table2 on table1.common_column=table2.common_column
             
              Quiz
=>join products and categories tables

              Answer
select * from categories inner join products on categories.categoryid = products.categoryid;
select categories.categoryname,products.productid from categories inner join products on categories.categoryid = products.categoryid;


select * from categories inner join products on categories.categoryid=products.categoryid;

             Joining more than two tables
select * from (((categories inner join products on categories.categoryid=products.categoryid) inner join orderdetails on products.productid=orderdetails.productid) inner join suppliers on products.supplierid=suppliers.supplierid);

             All tables joined
select * from (((((((categories inner join products on categories.categoryid=products.categoryid) 
inner join orderdetails on products.productid=orderdetails.productid) 
inner join suppliers on products.supplierid=suppliers.supplierid) 
inner join orders on orderdetails.orderid=orders.orderid) 
inner join customers on orders.customerid=customers.customerid) 
inner join employees on employees.employeeid=orders.employeeid) 
inner join shippers on shippers.shipperid=orders.shipperid);
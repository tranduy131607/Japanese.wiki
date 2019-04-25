--document
https://doc-0c-5s-docs.googleusercontent.com/docs/securesc/ha0ro937gcuc7l7deffksulhg5h7mbp1/nr1krboigrltgmaced94hn28or5imvrn/1556208000000/03343528900152309191/*/1zKyUt_OgMSTcwqf6MKzuN5__jLz1NNFH?e=download

https://doc-0c-5s-docs.googleusercontent.com/docs/securesc/ha0ro937gcuc7l7deffksulhg5h7mbp1/hsa6mepdunsjsvncnu1cs9jv28aa69nt/1556208000000/03343528900152309191/*/1n0_C-KxZxGlBQEMTr6o4f5QTGrKBOqda?e=download

https://doc-0g-5s-docs.googleusercontent.com/docs/securesc/ha0ro937gcuc7l7deffksulhg5h7mbp1/gns9gmrq6hj5gmbk4c7n8iu3dnqfh4aa/1556208000000/03343528900152309191/*/1z9nH8Iuany4-gzYyHFllQDK5z4zSUTTV?e=download

https://doc-00-5s-docs.googleusercontent.com/docs/securesc/ha0ro937gcuc7l7deffksulhg5h7mbp1/rqa3uhpvuup0gs478ks3ll5ja88eqm4v/1556208000000/03343528900152309191/*/1-YooIZMzikGbm698v9WXqPj2m8aNrMVk?e=download

-------------Select data into column in select statement ---------------------------------
 public void Linq43()
    {
        List<Customer> customers = GetCustomerList();
     
        var customerOrderGroups =
            from c in customers
            select
                new
                {
                    c.CompanyName,
                    YearGroups =
                        from o in c.Orders
                        group o by o.OrderDate.Year into yg
                        select
                            new
                            {
                                Year = yg.Key,
                                MonthGroups =
                                    from o in yg
                                    group o by o.OrderDate.Month into mg
                                    select new { Month = mg.Key, Orders = mg }
                            }
                };
     
        ObjectDumper.Write(customerOrderGroups, 3);
    }


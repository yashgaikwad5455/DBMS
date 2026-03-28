# **ODD EVEN**

SQL> declare

&nbsp; 2  n number

&nbsp; 3  ;

&nbsp; 4  begin

&nbsp; 5  n:=\&n;

&nbsp; 6  if mod(n,2)=0 then

&nbsp; 7   dbms\_output.put\_line('even');

&nbsp; 8  else

&nbsp; 9   dbms\_output.put\_line('odd');

&nbsp;10  end if;

&nbsp;11  end;

&nbsp;12  /











SQL> declare

&nbsp; 2  n number:=\&n;

&nbsp; 3  i number;

&nbsp; 4  begin

&nbsp; 5  for i in 1..n

&nbsp; 6  loop

&nbsp; 7  if mod(i,2)=0 then

&nbsp; 8    dbms\_output.put\_line(i);

&nbsp; 9  end if;

&nbsp;10  end loop;

&nbsp;11  end;

&nbsp;12  /









PL/SQL procedure successfully completed.



SQL> declare

&nbsp; 2  n number:=\&n;

&nbsp; 3  i number;

&nbsp; 4  begin

&nbsp; 5  for i in 1..n

&nbsp; 6  loop

&nbsp; 7  if mod(i,2)!=0 then

&nbsp; 8    dbms\_output.put\_line(i);

&nbsp; 9  end if;

&nbsp;10  end loop;

&nbsp;11  end;

&nbsp;12  /



PL/SQL procedure successfully completed.



















# FIND SMALLEST



SQL> declare

&nbsp; 2  a number;

&nbsp; 3  b number;

&nbsp; 4  c number;

&nbsp; 5  begin

&nbsp; 6  a:=\&a;

&nbsp; 7  b:=\&b;

&nbsp; 8  c:=\&c;

&nbsp; 9  if a<b and a<c then

&nbsp;10    dbms\_output.put\_line('a is min');

&nbsp;11  elsif b<a and b<c then

&nbsp;12    dbms\_output.put\_line('b is min');

&nbsp;13  else

&nbsp;14    dbms\_output.put\_line('c is min');

&nbsp;15  end if;

&nbsp;16  end;

&nbsp;17  /



PL/SQL procedure successfully completed.







# **FIND MAX**





SQL> declare

&nbsp; 2  a number;

&nbsp; 3  b number;

&nbsp; 4  c number;

&nbsp; 5  begin

&nbsp; 6  a:=\&a;

&nbsp; 7  b:=\&b;

&nbsp; 8  c:=\&c;

&nbsp; 9  if a>b and a>c then

&nbsp;10    dbms\_output.put\_line('a is max');

&nbsp;11  elsif b>a and b>c then

&nbsp;12    dbms\_output.put\_line('b is max');

&nbsp;13  else

&nbsp;14    dbms\_output.put\_line('c is max');

&nbsp;15  end if;

&nbsp;16  end;

&nbsp;17  /

PL/SQL procedure successfully completed.







# **FACTORIAL**







SQL> declare

&nbsp; 2  n number:=\&n;

&nbsp; 3  f number:=1;

&nbsp; 4  begin

&nbsp; 5  for i in 1..n

&nbsp; 6  loop

&nbsp; 7  f:=f\*i;

&nbsp; 8  end loop;

&nbsp; 9  dbms\_output.put\_line(f);

&nbsp;10  end;

&nbsp;11  /



PL/SQL procedure successfully completed.



PL/SQL procedure successfully completed.









# **ARMSTRONG**



SQL> declare

&nbsp; 2  n number:=\&n;

&nbsp; 3  r number;

&nbsp; 4  s number:=0;

&nbsp; 5  num number;

&nbsp; 6  t number;

&nbsp; 7  begin

&nbsp; 8  num:=n;

&nbsp; 9  t:=n;

&nbsp;10  while(num>0)

&nbsp;11  loop

&nbsp;12  r:=mod(num,10);

&nbsp;13  s:=s+r\*r\*r;

&nbsp;14  num:=floor(num/10);

&nbsp;15  end loop;

&nbsp;16  if t=s then

&nbsp;17  dbms\_output.put\_line('armstrong');

&nbsp;18  else

&nbsp;19  dbms\_output.put\_line('not armstrong');

&nbsp;20  end if;

&nbsp;21  end;

&nbsp;22  /









# **UPTO ARMSTRONG**



SQL> declare

&nbsp; 2  n number:=\&n;

&nbsp; 3  r number;

&nbsp; 4  s number;

&nbsp; 5  i number;

&nbsp; 6  num number;

&nbsp; 7  begin

&nbsp; 8  for i in 1..n

&nbsp; 9  loop

&nbsp;10  num:=i;

&nbsp;11  s:=0;

&nbsp;12  while(num>0)

&nbsp;13  loop

&nbsp;14  r:=mod(num,10);

&nbsp;15  s:=s+r\*r\*r;

&nbsp;16  num:=floor(num/10);

&nbsp;17  end loop;

&nbsp;18  if s=i then

&nbsp;19  dbms\_output.put\_line(i);

&nbsp;20  end if;

&nbsp;21  end loop;

&nbsp;22  end;

&nbsp;23  /

Enter value for n: 1000

old   2: n number:=\&n;

new   2: n number:=1000;

1

153

370

371

407



PL/SQL procedure successfully completed.









# **UPTO PALINDROME**

SQL> declare

&nbsp; 2  n number:=\&n;

&nbsp; 3  s number:=0;

&nbsp; 4  r number;

&nbsp; 5  num number;

&nbsp; 6  t number;

&nbsp; 7  begin

&nbsp; 8  num:=n;

&nbsp; 9  t:=n;

&nbsp;10  while(num>0)

&nbsp;11  loop

&nbsp;12  r:=mod(num,10);

&nbsp;13  s:=s\*10+r;

&nbsp;14  num:=floor(num/10);

&nbsp;15  end loop;

&nbsp;16  if s=t then

&nbsp;17  dbms\_output.put\_line('palindrome');

&nbsp;18  else

&nbsp;19  dbms\_output.put\_line(' not palindrome');

&nbsp;20  end if;

&nbsp;21  end;

&nbsp;22  /

















SQL>  declare

&nbsp; 2      n number:=\&n;

&nbsp; 3      r number;

&nbsp; 4      s number;

&nbsp; 5      i number;

&nbsp; 6      num number;

&nbsp; 7      begin

&nbsp; 8      for i in 1..n

&nbsp; 9      loop

&nbsp;10     num:=i;

&nbsp;11     s:=0;

&nbsp;12     while(num>0)

&nbsp;13     loop

&nbsp;14     r:=mod(num,10);

&nbsp;15     s:=s\*10+r;

&nbsp;16     num:=floor(num/10);

&nbsp;17     end loop;

&nbsp;18     if s=i then

&nbsp;19     dbms\_output.put\_line(i);

&nbsp;20     end if;

&nbsp;21     end loop;

&nbsp;22   end;

&nbsp;23  /



















PL/SQL procedure successfully completed.



SQL> declare

&nbsp; 2  n number:=\&n;

&nbsp; 3  r number;

&nbsp; 4  s number:=0;

&nbsp; 5  t number;

&nbsp; 6  begin

&nbsp; 7  while(n>0)

&nbsp; 8  loop

&nbsp; 9  r:=mod(n,10);

&nbsp;10  s:=s\*10+r;

&nbsp;11  n:=floor(n/10);

&nbsp;12  end loop;

&nbsp;13  dbms\_output.put\_line(s);

&nbsp;14  end;

&nbsp;15  /



PL/SQL procedure successfully completed.









# **UPTO PRIME**





SQL> declare

&nbsp; 2  n number:=\&n;

&nbsp; 3  c number:=0;

&nbsp; 4  begin

&nbsp; 5  for i in 1..n

&nbsp; 6  loop

&nbsp; 7  if mod(n,i)=0 then

&nbsp; 8  c:=c+1;

&nbsp; 9

&nbsp;10  end if;

&nbsp;11  end loop;

&nbsp;12  if c=2 then

&nbsp;13  dbms\_output.put\_line('prime');

&nbsp;14  else

&nbsp;15  dbms\_output.put\_line('not prime');

&nbsp;16  end if;

&nbsp;17  end;

&nbsp;18  /

PL/SQL procedure successfully completed.











SQL> declare

&nbsp; 2  n number:=\&n;

&nbsp; 3  i number;

&nbsp; 4  j number;

&nbsp; 5  c number;

&nbsp; 6  begin

&nbsp; 7  for i in 2..n

&nbsp; 8  loop

&nbsp; 9  c:=0;

&nbsp;10  for j in 2..i-1

&nbsp;11  loop

&nbsp;12  if mod(i,j)=0 then

&nbsp;13  c:=1;

&nbsp;14  end if;

&nbsp;15  end loop;

&nbsp;16  if c=0 then

&nbsp;17  dbms\_output.put\_line(i);

&nbsp;18  end if;

&nbsp;19  end loop;

&nbsp;20  end;

&nbsp;21  /







PL/SQL procedure successfully completed.



PL/SQL procedure successfully completed.









SQL> declare

&nbsp; 2  n number:=1;

&nbsp; 3  begin

&nbsp; 4  loop

&nbsp; 5  exit when n>10;

&nbsp; 6  dbms\_output.put\_line(n);

&nbsp; 7  n:=n+1;

&nbsp; 8  end loop;

&nbsp; 9  end;

&nbsp;10  /













PL/SQL procedure successfully completed.



SQL> declare

&nbsp; 2  n number:=1;

&nbsp; 3  begin

&nbsp; 4  while n<=10

&nbsp; 5  loop

&nbsp; 6  dbms\_output.put\_line(n);

&nbsp; 7  n:=n+1;

&nbsp; 8  end loop;

&nbsp; 9  end;

&nbsp;10  /





PL/SQL procedure successfully completed.



SQL> begin

&nbsp; 2  for i in 1..10

&nbsp; 3  loop

&nbsp; 4  dbms\_output.put\_line(i);

&nbsp; 5  end loop;

&nbsp; 6  end;

&nbsp; 7  /









PL/SQL procedure successfully completed.



SQL> begin

&nbsp; 2  for i in reverse 1..10

&nbsp; 3  loop

&nbsp; 4  dbms\_output.put\_line(i);

&nbsp; 5  end loop;

&nbsp; 6  end;

&nbsp; 7  /





PL/SQL procedure successfully completed.



SQL> create or replace procedure sum1(a number,b number)

&nbsp; 2  is

&nbsp; 3  c number;

&nbsp; 4  begin

&nbsp; 5  c:=a+b;

&nbsp; 6  dbms\_output.put\_line(c);

&nbsp; 7  end;

&nbsp; 8  /



Procedure created.



SQL> execute sum1(10,20);

30



PL/SQL procedure successfully completed.



SQL> declare

&nbsp; 2  x number:=\&x;

&nbsp; 3  y number:=\&y;

&nbsp; 4  begin

&nbsp; 5  sum1(x,y);

&nbsp; 6  end;

&nbsp; 7  /

Enter value for x: 20

old   2: x number:=\&x;

new   2: x number:=20;

Enter value for y: 30

old   3: y number:=\&y;

new   3: y number:=30;

50



PL/SQL procedure successfully completed.



SQL> create table emp

&nbsp; 2  (eno number(4),

&nbsp; 3  name varchar2(20),

&nbsp; 4  sal number(7));



Table created.



SQL> insert into emp values(101,'abc',5000);



1 row created.



SQL> insert into emp values(102,'xyz',10000);



1 row created.



SQL> select \*from emp;



&nbsp;      ENO NAME                        SAL

---------- -------------------- ----------

&nbsp;      101 abc                        5000

&nbsp;      102 xyz                       10000



SQL> create or replace procedure dis(veno number)

&nbsp; 2  is

&nbsp; 3  vname varchar2(20);

&nbsp; 4  begin

&nbsp; 5  select name into vname from emp where eno=veno;

&nbsp; 6  end;

&nbsp; 7  /



Procedure created.



SQL> execute dis(101);



PL/SQL procedure successfully completed.



SQL> create or replace procedure dis2(veno number)

&nbsp; 2  is

&nbsp; 3  vname varchar2(20);

&nbsp; 4  begin

&nbsp; 5  select name into vname from emp where eno=veno;

&nbsp; 6  dbms\_output.put\_line(vname);

&nbsp; 7  end;

&nbsp; 8  /



Procedure created.



SQL> execute dis2(102);

xyz



PL/SQL procedure successfully completed.



SQL> /



Procedure created.



SQL> execute dis2(101);

abc



PL/SQL procedure successfully completed.



SQL> create or replace procedure ins(vno number,vname varchar2,vsal number)

&nbsp; 2  is

&nbsp; 3  begin

&nbsp; 4  insert into emp values(vno,vname,vsal);

&nbsp; 5  dbms\_output.put\_line('record inserted');

&nbsp; 6  end;

&nbsp; 7  /



Procedure created.



SQL> execute ins(103,'pqr',50000);

record inserted







SQL> select \*from emp;



&nbsp;      ENO NAME                        SAL

---------- -------------------- ----------

&nbsp;      101 abc                        5000

&nbsp;      102 xyz                       10000

&nbsp;      103 pqr                       50000

















SQL> create or replace procedure dis3

&nbsp; 2

&nbsp; 3  is

&nbsp; 4  r emp%rowtype;

&nbsp; 5  begin

&nbsp; 6  select \* into r from emp;

&nbsp; 7  dbms\_output.put\_line(r.eno||' '||r.name||' ' ||r.sal);end;

&nbsp; 8  /



Procedure created.



SQL> create or replace procedure dis4

&nbsp; 2  is

&nbsp; 3  r emp%rowtype;

&nbsp; 4  begin

&nbsp; 5  select \* into r from emp where eno=102;

&nbsp; 6  dbms\_output.put\_line(r.eno||' '||r.name||' ' ||r.sal);end;

&nbsp; 7  end;

&nbsp; 8  /



Warning: Procedure created with compilation errors.



SQL> create or replace procedure dis4

&nbsp; 2  is

&nbsp; 3  r emp%rowtype;

&nbsp; 4  begin

&nbsp; 5  select \* into r from emp where eno=102;

&nbsp; 6  dbms\_output.put\_line(r.eno||' '||r.name||' ' ||r.sal);

&nbsp; 7  end;

&nbsp; 8  /



Procedure created.



SQL> execute dis4;

102 xyz 10000



PL/SQL procedure successfully completed.



SQL> create or replace procedure del

&nbsp; 2  is

&nbsp; 3  begin

&nbsp; 4  delete from emp where eno=1;

&nbsp; 5  dbms\_output.put\_line('record delete');

&nbsp; 6  end;

&nbsp; 7  /



Procedure created.



SQL> execute del

record delete



PL/SQL procedure successfully completed.



SQL> select \*from emp;



&nbsp;      ENO NAME                        SAL

---------- -------------------- ----------

&nbsp;      101 abc                        5000

&nbsp;      102 xyz                       10000

&nbsp;      103 pqr                       50000



SQL> create or replace procedure del

&nbsp; 2  is

&nbsp; 3  begin

&nbsp; 4  delete from emp where eno=101;

&nbsp; 5  dbms\_output.put\_line('record delete');

&nbsp; 6  end;

&nbsp; 7  /



Procedure created.



SQL> execute del

record delete



PL/SQL procedure successfully completed.



SQL> select \*from emp;



&nbsp;      ENO NAME                        SAL

---------- -------------------- ----------

&nbsp;      102 xyz                       10000

&nbsp;      103 pqr                       50000



SQL>


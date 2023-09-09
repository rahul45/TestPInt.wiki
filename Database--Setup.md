create table employee(
eid NUMBER(20) not null,
salary NUMBER(20) default 10000,
did NUMBER(20) default 2,
ename VARCHAR2(200 char) DEFAULT 'Piyush',
PRIMARY KEY (eid)
);

create table dept(did number(20),
dname varchar2(200) default 'Computer',
primary key (did)
);

drop table dept;
insert into dept(did,dname) values(3,'APPS');


insert into employee(eid,salary,did,ename) values(128,12000,2,'rabby');
insert into employee(eid,salary,did,ename) values(129,70400,2,'prot');
insert into employee(eid,salary,did,ename) values(130,60000,2,'tommy');
insert into employee(eid,salary,did,ename) values(131,560000,3,'jimmy');
insert into employee(eid,salary,did,ename) values(132,550000,3,'alaska');


select * from employee;
select * from dept;
delete  from dept;
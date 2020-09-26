### How to generate XML from SQL and SQL from XML


```sql

     -- https://oracle-base.com/articles/misc/xmltable-convert-xml-data-into-rows-and-columns-using-sql


    CREATE TABLE DEPT (
      DEPTNO NUMBER(2) CONSTRAINT PK_DEPT PRIMARY KEY,
      DNAME VARCHAR2(14),
      LOC VARCHAR2(13)
    ) ;

    CREATE TABLE EMP (
      EMPNO NUMBER(4) CONSTRAINT PK_EMP PRIMARY KEY,
      ENAME VARCHAR2(10),
      JOB VARCHAR2(9),
      MGR NUMBER(4),
      HIREDATE DATE,
      SAL NUMBER(7,2),
      COMM NUMBER(7,2),
      DEPTNO NUMBER(2) CONSTRAINT FK_DEPTNO REFERENCES DEPT
    );

    INSERT INTO DEPT VALUES (10,'ACCOUNTING','NEW YORK');
    INSERT INTO DEPT VALUES (20,'RESEARCH','DALLAS');
    INSERT INTO DEPT VALUES (30,'SALES','CHICAGO');
    INSERT INTO DEPT VALUES (40,'OPERATIONS','BOSTON');

    INSERT INTO EMP VALUES (7369,'SMITH','CLERK',7902,to_date('17-12-1980','dd-mm-yyyy'),800,NULL,20);
    INSERT INTO EMP VALUES (7499,'ALLEN','SALESMAN',7698,to_date('20-2-1981','dd-mm-yyyy'),1600,300,30);
    INSERT INTO EMP VALUES (7521,'WARD','SALESMAN',7698,to_date('22-2-1981','dd-mm-yyyy'),1250,500,30);
    INSERT INTO EMP VALUES (7566,'JONES','MANAGER',7839,to_date('2-4-1981','dd-mm-yyyy'),2975,NULL,20);
    INSERT INTO EMP VALUES (7654,'MARTIN','SALESMAN',7698,to_date('28-9-1981','dd-mm-yyyy'),1250,1400,30);
    INSERT INTO EMP VALUES (7698,'BLAKE','MANAGER',7839,to_date('1-5-1981','dd-mm-yyyy'),2850,NULL,30);
    INSERT INTO EMP VALUES (7782,'CLARK','MANAGER',7839,to_date('9-6-1981','dd-mm-yyyy'),2450,NULL,10);
    INSERT INTO EMP VALUES (7788,'SCOTT','ANALYST',7566,to_date('13-JUL-87','dd-mm-rr')-85,3000,NULL,20);
    INSERT INTO EMP VALUES (7839,'KING','PRESIDENT',NULL,to_date('17-11-1981','dd-mm-yyyy'),5000,NULL,10);
    INSERT INTO EMP VALUES (7844,'TURNER','SALESMAN',7698,to_date('8-9-1981','dd-mm-yyyy'),1500,0,30);
    INSERT INTO EMP VALUES (7876,'ADAMS','CLERK',7788,to_date('13-JUL-87', 'dd-mm-rr')-51,1100,NULL,20);
    INSERT INTO EMP VALUES (7900,'JAMES','CLERK',7698,to_date('3-12-1981','dd-mm-yyyy'),950,NULL,30);
    INSERT INTO EMP VALUES (7902,'FORD','ANALYST',7566,to_date('3-12-1981','dd-mm-yyyy'),3000,NULL,20);
    INSERT INTO EMP VALUES (7934,'MILLER','CLERK',7782,to_date('23-1-1982','dd-mm-yyyy'),1300,NULL,10);
    COMMIT;




    CREATE TABLE xml_tab (
      id        NUMBER,
      xml_data  XMLTYPE
    );

    -- Tag-Based XML

    SELECT ((XMLELEMENT("employees",
               XMLAGG(
                 XMLELEMENT("employee",
                   XMLFOREST(
                     e.empno AS "empno",
                     e.ename AS "ename",
                     e.job AS "job",
                     TO_CHAR(e.hiredate, 'DD-MON-YYYY') AS "hiredate"
                   )
                 )
               ) 
             ))) x
      FROM   emp e
    ;


    DECLARE
      l_xmltype XMLTYPE;
    BEGIN
      SELECT XMLELEMENT("employees",
               XMLAGG(
                 XMLELEMENT("employee",
                   XMLFOREST(
                     e.empno AS "empno",
                     e.ename AS "ename",
                     e.job AS "job",
                     TO_CHAR(e.hiredate, 'DD-MON-YYYY') AS "hiredate"
                   )
                 )
               ) 
             )
      INTO   l_xmltype
      FROM   emp e;

      INSERT INTO xml_tab VALUES (1, l_xmltype);
      COMMIT;
    END;
    /

    select * from XML_TAB;


    select xmlserialize(document xml_data as clob indent size = 2) from XML_TAB;

    -- oder:
    select x.xml_data.getclobval()
    from   XML_TAB x;

    -- In Tabelle konvertieren:
    select 
      --x.*,
      xt.*
    from   XML_TAB x,
           xmltable('/employees/employee'
             passing x.xml_data
             columns 
               empno     varchar2(4)  path 'empno',
               ename     varchar2(10) path 'ename',
               job       varchar2(9)  path 'job',
               hiredate  varchar2(11) path 'hiredate'
             ) xt
      where x.id = 1;

    -- ------------------------------------------------------------------
    -- Attribute-Based XML
    -- ------------------------------------------------------------------

    SELECT XMLELEMENT("employees",
               XMLAGG(
                 XMLELEMENT("employee",
                   XMLATTRIBUTES(
                     e.empno AS "empno",
                     e.ename AS "ename",
                     e.job AS "job",
                     TO_CHAR(e.hiredate, 'DD-MON-YYYY') AS "hiredate"
                   )
                 )
               ) 
             )
      FROM   emp e
    ;

    /*
    <employees>
      <employee empno="7369" ename="SMITH" job="CLERK" hiredate="17-DEC-1980"></employee>
      <employee empno="7499" ename="ALLEN" job="SALESMAN" hiredate="20-FEB-1981"></employee>
      <employee empno="7521" ename="WARD" job="SALESMAN" hiredate="22-FEB-1981"></employee>
      <employee empno="7566" ename="JONES" job="MANAGER" hiredate="02-APR-1981"></employee>
      <employee empno="7654" ename="MARTIN" job="SALESMAN" hiredate="28-SEP-1981"></employee>
      <employee empno="7698" ename="BLAKE" job="MANAGER" hiredate="01-MAY-1981"></employee>
      <employee empno="7782" ename="CLARK" job="MANAGER" hiredate="09-JUN-1981"></employee>
      <employee empno="7788" ename="SCOTT" job="ANALYST" hiredate="19-APR-1987"></employee>
      <employee empno="7839" ename="KING" job="PRESIDENT" hiredate="17-NOV-1981"></employee>
      <employee empno="7844" ename="TURNER" job="SALESMAN" hiredate="08-SEP-1981"></employee>
      <employee empno="7876" ename="ADAMS" job="CLERK" hiredate="23-MAY-1987"></employee>
      <employee empno="7900" ename="JAMES" job="CLERK" hiredate="03-DEC-1981"></employee>
      <employee empno="7902" ename="FORD" job="ANALYST" hiredate="03-DEC-1981"></employee>
      <employee empno="7934" ename="MILLER" job="CLERK" hiredate="23-JAN-1982"></employee>
    </employees>
    */

    DECLARE
      l_xmltype XMLTYPE;
    BEGIN
      SELECT XMLELEMENT("employees",
               XMLAGG(
                 XMLELEMENT("employee",
                   XMLATTRIBUTES(
                     e.empno AS "empno",
                     e.ename AS "ename",
                     e.job AS "job",
                     TO_CHAR(e.hiredate, 'DD-MON-YYYY') AS "hiredate"
                   )
                 )
               ) 
             )
      INTO   l_xmltype
      FROM   emp e;

      INSERT INTO xml_tab VALUES (2, l_xmltype);
      COMMIT;
    END;
    /

    SELECT x.xml_data.getClobVal()
    FROM   xml_tab x
    where id = 2;

    SELECT xt.*
    FROM   xml_tab x,
           XMLTABLE('/employees/employee'
             PASSING x.xml_data
             COLUMNS 
               empno     VARCHAR2(4)  PATH '@empno',
               ename     VARCHAR2(10) PATH '@ename',
               job       VARCHAR2(9)  PATH '@job',
               hiredate  VARCHAR2(11) PATH '@hiredate'
             ) xt
    where x.id = 2
    ;

```


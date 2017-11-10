use Prepared statement instead of string-concatenating.

----新增----
test this SQL statement 



`INSERT INTO PRODUCT_ORDER(PDO_NO, MEM_NO, SLR_NO) VALUES('OD'||TO_CHAR(SYSDATE,'RRMMDD')||'-'||(LPAD(TO_CHAR(PDO_NO_SEQ.NEXTVAL),6,'0')), 'MB00000001', 'SL00000001');`

into Prepared statement 

`"INSERT INTO PRODUCT_ORDER(PDO_NO, MEM_NO, SLR_NO) VALUES('OD'||TO_CHAR(SYSDATE,'RRMMDD')||'-'||(LPAD(TO_CHAR(PDO_NO_SEQ.NEXTVAL),6,'0')), ?, ?)"`
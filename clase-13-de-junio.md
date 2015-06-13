CREATE TABLE USUARIO1 (ID_USUARIO1 INTEGER,
 NOMBRE VARCHAR2(120),
 EMAIL VARCHAR2(90), SUELDO_BASE FLOAT,
CONSTRAINT ID_USUARIO1_PK PRIMARY KEY(ID_USUARIO1));


create sequence sec_usuario1
start with 1
increment by 1
nomaxvalue;

create or replace PROCEDURE GUARDAR_USUARIO1(
MY_ID_USUARIO1 OUT INTEGER, MY_NOMBRE IN VARCHAR2,
MY_EMAIL IN VARCHAR2, MY_SUELDO_BASE IN FLOAT)
AS
BEGIN 
SELECT SEC_USUARIO1.NEXTVAL INTO MY_ID_USUARIO1 FROM DUAL;
INSERT INTO USUARIO1 VALUES(MY_ID_USUARIO1, MY_NOMBRE,
MY_EMAIL, MY_SUELDO_BASE);
END;
/

DECLARE
  MY_ID INTEGER;
BEGIN
  GUARDAR_USUARIO1(MY_ID,'CHANA','CHANA@GMAIL.COM',6000);
  GUARDAR_USUARIO1(MY_ID,'PANCRACIO','PAN@GMAIL.COM',5000);
  GUARDAR_USUARIO1(MY_ID,'PETRONILA','PETRO@GMAIL.COM',8000);
END;
/

SELECT * FROM usuario1;

--EMPEZAMOS EL CURSOR EXPLICITO CON UPDATE

declare 
sueldo_hora integer := 200;
cursor cur_pagar_nomina is select * from usuario1 for update;
begin
for rec_usuario1 in cur_pagar_nomina loop
if rec_usuario1.sueldo_base >= 6000 then 
update usuario1 set sueldo_base=rec_usuario1.sueldo_base+48*300 where
current of cur_pagar_nomina;
else
update usuario1 set sueldo_base=rec_usuario1.sueldo_base+48*200 where
current of cur_pagar_nomina;
end if;
end loop;
dbms_output.put_line('Pago de nomina exitoso!!');
end;
/

select * from usuario1;
create table facil( nombre varchar2(120),edad integer);
--agragremos un procedimiento para guardar en la tabla facil impondremos una regla que impida que se registre
--un menor de edad

create or replace procedure guardar_facil(my_nombre in varchar2,
my_edad in integer)
as
begin
if my_edad<18 then
RAISE_APPLICATION_ERROR(-20001,'Lo siento imposible registrarse');
end if;
dbms_output.put_line('Usuario mayor de edad guardado');
insert into facil values(my_nombre, my_edad);
end;
/

set serveroutput on;

--invocamos el procemiento guardar_facil
begin
guardar_facil('Juan',12);
end;
/

create or replace guaradar_avion(
my_id_avion out integer, my_id_aerolinea in integer,
my_asientos in integer)
as
begin
if my_asientos >200 then
raise_application_error(-20001,'Ningun avion puede llevar mas de 200 pasjeros');
end if;
select sec_avion.nextval into my_id_avion from dual;
insert into avion values(mu_id_avion, my_id_aerolinea,
my_asiento);
end;
/


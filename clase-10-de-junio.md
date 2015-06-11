set serveroutput on;

declare 
algo varchar2(120);
begin
dbms_output.put_line('Probaremos un cursor implicito');
--cursor implicito
select nombre into algo from usuario1 where id_usuario1=1;
dbms_output.put_line('En la memoria global esta'||algo);
end;
/


--el mismo ejercicio con cursor explicito para obtener muchas folas en memoria 

declare 
cursor cur_usuario1 is select from usuario1;
begin
for rec_usuario1 in cur_usuario1 loop

dbms_output.put_line('En este momento esta en memoria:'||rec_usuario1.nombre);
end loop;
end;
/


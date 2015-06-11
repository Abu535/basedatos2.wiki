set serveroutput on;

declare 
algo varchar2(120);
begin
dbms_output.put_line('Probaremo un cursor implicito');
--cursor implicito osea solo un registro
select nombre into algo from usuario1 where id_usuario1=1;
dbms_output.put_line('En la memoria global esta '|| algo);
end;
/

--cursor explicito para optener muchos registros en memoria
declare
cursor cur_usuario1 is select * from usuario1;
begin
for rec_usuario in cur_usuario1 loop
dbms_output.put_line('eneste momento esta en memoria '||rec_usuario.nombre);
end loop;
end;
/
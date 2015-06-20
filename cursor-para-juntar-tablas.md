CREATE TABLE Aerolinia (ID_aerolinia INTEGER, nombre_aero VARCHAR(120),
CONSTRAINT ID_aerolinia_PK PRIMARY KEY(ID_aerolinia));


create sequence sec_aerolinia
start with 1
increment by 1
nomaxvalue;

CREATE TABLE Avion 
(ID_avion INTEGER, 
ID_aerolinia integer,
 asientos INTEGER,
CONSTRAINT ID_avion_PK PRIMARY KEY(ID_avion),
CONSTRAINT ID_aerolinia_FK Foreign key(ID_aerolinia) REFERENCES Aerolinia(ID_aerolinia));


create sequence sec_avion
start with 1
increment by 1
nomaxvalue;

create or replace PROCEDURE Guardar_aerolinia(MY_ID_aerolinia OUT INTEGER, MY_nombre_aero IN Varchar2) AS
begin
select sec_aerolinia.nextval into MY_ID_aerolinia FROM DUAL;
INSERT INTO Aerolinia values (MY_ID_aerolinia , MY_nombre_aero);
end;
/
declare 
valor1 INTEGER;
begin
GUARDAR_AEROLINIA(valor1,'Aeromexico');
GUARDAR_AEROLINIA(valor1,'Continental Airlineas');
GUARDAR_AEROLINIA(valor1,'Airbus');
end;
/

create or replace procedure Guardar_avion(MY_ID_avion OUT INTEGER,MY_ID_aerolinia IN INTEGER,MY_asientos IN INTEGER) AS
begin
select sec_avion.nextval into MY_ID_avion FROM DUAL;

insert into Avion values (MY_ID_avion,MY_ID_aerolinia,MY_asientos);
end;
/

declare
valor2 INTEGER;
begin
GUARDAR_AVION (valor2,1,200);
GUARDAR_AVION (valor2,5,200);
GUARDAR_AVION (valor2,6,120);
GUARDAR_AVION (valor2,7,140);
end;
/
select * FROM Avion;
set Serveroutput on;
declare 
cursor cur_aeropuerto IS select aero.nombre_aero, avi.asientos FROM Aerolinia Aero,Avion avi where aero.ID_aerolinia=avi.Id_aerolinia;
begin
for rec_registro IN cur_aeropuerto loop
dbms_output.put_line('Aerolinia:  '||rec_registro.nombre_aero||'  El numero de asientos es:  '||rec_registro.asientos);
end loop;
end;
/

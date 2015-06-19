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
GUARDAR_AEROLINIA(valor1,'mexicana');
end;
/

create or replace procedure Guardar_avion(MY_ID_avion OUT INTEGER,MY_ID_aerolinia IN INTEGER,MY_asientos IN INTEGER) AS
begin
select sec_avion.nextval into MY_ID_avion FROM DUAL;

insert into Avion values (MY_ID_avion,MY_ID_aerolinia,MY_asientos);
end;
/

declare
valor1 INTEGER;
valor2 INTEGER;
begin
valor1:=sec_aerolinia.nextval;
GUARDAR_AVION (valor2,valor1,200);
end;
/


CREATE TABLE Pasajeros (ID_pasajeros INTEGER, ID_aerolinia integer,
 nombre_pasa varchar2(120),
 edad integer,
 no_asientos integer,
CONSTRAINT ID_pasajeros_PK PRIMARY KEY(ID_pasajeros),
CONSTRAINT ID_aerolinia_FK Foreign key(ID_aerolinia) REFERENCES Aerolinia(ID_aerolinia));

create sequence sec_pasajeros
start with 1
increment by 1
nomaxvalue;




CREATE TABLE Vuelo (ID_vuelo INTEGER, ID_aerolinia integer, ID_pasajeros,
 origen varchar2(120),
 destino varchar2(120),
 fecha integer,
CONSTRAINT ID_vuelo_PK PRIMARY KEY(ID_vuelo),
CONSTRAINT ID_aerolinia_FK Foreign key(ID_aerolinia) REFERENCES Aerolinia(ID_aerolinia),
CONSTRAINT ID_pasajeros_FK Foreign key(ID_pasajeros) REFERENCES Pasajeros(ID_pasajeros));

create sequence sec_pasajeros
start with 1
increment by 1
nomaxvalue;

select * FROM Avion;

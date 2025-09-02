# vistas_naterializadas.base.de.datos

VISTAS MATERIALIZADAS 
-------------------------------------
a. 

CREATE  MATERIALIZED VIEW V1 AS
SELECT SUM(sueldo) as "suma"
FROM funcionario
WHERE especialidad='Cajero';

SELECT * FROM V1;

b. 

CREATE  MATERIALIZED VIEW V2 AS
SELECT AVG(sueldo) AS "promedio"
FROM funcionario
WHERE tipo = 'Administrativo';

SELECT *FROM V2

c. 

CREATE MATERIALIZED VIEW V3 AS
SELECT COUNT(*) AS "Conteo_funcionarios"
FROM funcionario
WHERE tipo = 'Finanzas';


SELECT * FROM V3;

d. 

CREATE  MATERIALIZED VIEW V4 AS
SELECT COUNT (*) AS "cuenta"
FROM proyecto;
                                           
SELECT * FROM V4

e.

CREATE  MATERIALIZED VIEW V5 AS
SELECT COUNT (*) AS "Conteo"
FROM proyecto
WHERE nombre_proyecto LIKE 'C%';

SELECT * FROM V5


CREACIÓN DE VISTAS 
--------------------------------------
a.

CREATE VIEW V6 AS
SELECT nombre, direccion AS Datos
FROM funcionario
WHERE fecha_contrato LIKE '/2005';

SELECT * FROM V6;

b. 

CREATE VIEW V7 AS
SELECT nombre AS nombres_funcionarios
FROM funcionario
WHERE (SYSDATE - TO_DATE(fecha_contrato, 'MM-DD-YYYY')) / 365 > 20;

SELECT * FROM V7;
  
--c. 

CREATE VIEW V8 ("Nombre_Funcionario","Especialidad_Funcionario") AS
SELECT nombre, tipo
FROM funcionario
WHERE especialidad LIKE 'Contador' ;

SELECT * FROM V8;

d. 

CREATE VIEW V9 ("Nombre_Funcionario", "Tipo_Funcionario") AS
SELECT nombre, tipo
FROM funcionario
WHERE nombre LIKE 'J%';

SELECT * FROM V9;

e. 

CREATE OR REPLACE VIEW V10 AS
SELECT AVG(Sueldo) AS "Promedio_Sueldo"
FROM funcionario
WHERE especialidad ='Secretaria'
and tipo = 'Administrativo' 
WITH READ ONLY;

SELECT * from V10;

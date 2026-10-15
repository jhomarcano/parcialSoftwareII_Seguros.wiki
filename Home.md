## Diagrama Arquitectura Hexagonal
<img width="2026" height="823" alt="DiagramaHexagonal_Software" src="https://github.com/user-attachments/assets/0a2cd673-6e85-4835-b1a8-c0217517561b" />



## Diagrama de clases
<img width="692" height="544" alt="diagramaSeguros" src="https://github.com/user-attachments/assets/376ce878-28ea-4d9a-accd-99558fdc9854" />

## Querrys
```
-- =====================================================================
-- Esquema de la base de datos de seguros (PostgreSQL)
--
-- 1) Crear la base de datos (una sola vez, conectado como postgres):
--        CREATE DATABASE segurosdb;
-- 2) Conectarse a segurosdb y ejecutar el resto de este script.
-- =====================================================================

-- Eliminar tablas si ya existen (útil para reiniciar pruebas en desarrollo)
DROP TABLE IF EXISTS seguro_vida CASCADE;
DROP TABLE IF EXISTS seguro_vehiculo CASCADE;
DROP TABLE IF EXISTS seguro CASCADE;
DROP TABLE IF EXISTS asegurado CASCADE;

-- Tabla de Asegurados (datos predeterminados)
CREATE TABLE IF NOT EXISTS asegurado (
    identificacion      VARCHAR(20)  PRIMARY KEY,
    nombre              VARCHAR(100) NOT NULL,
    correo_electronico  VARCHAR(120) NOT NULL
);

-- Tabla Padre: Seguro
CREATE TABLE IF NOT EXISTS seguro (
    numero             VARCHAR(30)   PRIMARY KEY,
    fecha_expedicion   DATE          NOT NULL,
    valor              NUMERIC(14,2) NOT NULL CHECK (valor > 0),
    estado             VARCHAR(15)   NOT NULL
                       CHECK (estado IN ('ACTIVO', 'VENCIDO', 'CANCELADO')),
    tipo               VARCHAR(15)   NOT NULL
                       CHECK (tipo IN ('VIDA', 'VEHICULO')),
    id_asegurado       VARCHAR(20)   NOT NULL
                       REFERENCES asegurado (identificacion)
);

-- Tabla Hija: Seguro de Vida
CREATE TABLE IF NOT EXISTS seguro_vida (
    numero_seguro       VARCHAR(30)  PRIMARY KEY
                        REFERENCES seguro (numero) ON DELETE CASCADE,
    nombre_beneficiario VARCHAR(100) NOT NULL,
    parentesco          VARCHAR(50)  NOT NULL
);

-- Tabla Hija: Seguro de Vehículo
CREATE TABLE IF NOT EXISTS seguro_vehiculo (
    numero_seguro VARCHAR(30) PRIMARY KEY
                  REFERENCES seguro (numero) ON DELETE CASCADE,
    marca         VARCHAR(50) NOT NULL
);

-- Inserción de asegurados predeterminados
INSERT INTO asegurado (identificacion, nombre, correo_electronico) VALUES
    ('1001', 'Laura Gomez',     'laura.gomez@correo.com'),
    ('1002', 'Carlos Ramirez',  'carlos.ramirez@correo.com'),
    ('1003', 'Maria Fernandez', 'maria.fernandez@correo.com'),
    ('1004', 'Andres Lopez',    'andres.lopez@correo.com'),
    ('1005', 'Sofia Martinez',  'sofia.martinez@correo.com')
ON CONFLICT (identificacion) DO NOTHING;

```
## JavaDoc

   [Ver documentación JavaDoc](https://jhomarcano.github.io/parcialSoftwareII_Seguros/)
## Video

https://youtu.be/N_2iahFqLo0
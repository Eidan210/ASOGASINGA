<div align="center">

<a href="https://eidan210.github.io/portafolio-junior/">
  <img src="docs/assets/banner.svg" alt="ASOGASINGA" width="100%"/>
</a>

<br/>

![MySQL](https://img.shields.io/badge/MySQL-8-3F6212?style=for-the-badge&logo=mysql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-procedimientos_·_triggers_·_eventos-3F6212?style=for-the-badge)
![DBeaver](https://img.shields.io/badge/DBeaver-CE-3F6212?style=for-the-badge&logo=dbeaver&logoColor=white)

**Base de datos MySQL para una asociación ganadera.**<br/>
Procedimientos, funciones, triggers, eventos y usuarios por rol.

[El problema](#el-problema) ·
[Tecnologías](#tecnologías) ·
[Funciones clave](#funciones-clave) ·
[Evidencias](#evidencias) ·
[Instalación y uso](#instalación-y-uso) ·
[Aprendizajes](#aprendizajes)

</div>

---

## Sobre el proyecto

Base de datos **MySQL** para una asociación ganadera ficticia (ASOGASINGA): socios, fincas, ganado, vacunación, producción de leche, alimentación y empleados. Además del esquema relacional incluye **procedimientos almacenados**, **funciones**, **usuarios con privilegios por rol**, **triggers** de validación y auditoría, y **eventos programados**. Es el taller práctico del curso de Bases de Datos Avanzadas de Campuslands.

```mermaid
erDiagram
    socios ||--o{ fincas : "posee"
    municipios ||--o{ fincas : "ubica"
    fincas ||--o{ ganado : "alberga"
    tipos_ganado ||--o{ ganado : "clasifica"
    fincas ||--o{ empleados : "emplea"
    ganado ||--o{ vacunacion : "recibe"
    vacunas ||--o{ vacunacion : "se aplica en"
    veterinarios ||--o{ vacunacion : "aplica"
    ganado ||--o{ produccion_leche : "produce"
    ganado ||--o{ alimentacion : "consume"
    alimentos ||--o{ alimentacion : "se usa en"
    empleados ||--o{ auditoria_salarios : "audita"
    fincas ||--o{ resumen_semanal_fincas : "resume"

    ganado {
        int ganado_id PK
        varchar codigo_arete UK
        varchar raza
        varchar sexo
        date fecha_nacimiento
        decimal peso
        int finca_id FK
        int tipo_id FK
    }
    produccion_leche {
        int produccion_id PK
        int ganado_id FK
        date fecha
        decimal litros
    }
    vacunacion {
        int vacunacion_id PK
        int ganado_id FK
        int vacuna_id FK
        int veterinario_id FK
        date fecha_aplicacion
    }
```

## El problema

Una asociación ganadera necesita llevar en un solo lugar a sus socios, sus fincas y cada animal: vacunas, producción de leche, alimentación y personal. Los datos deben ser consistentes (pesos válidos, nada de revacunar antes de tiempo), quedar auditados cuando cambian los salarios y estar protegidos para que cada rol vea y modifique solo lo que le corresponde.

## Tecnologías

| Tecnología | Para qué se usa |
| :--- | :--- |
| **MySQL** | Esquema relacional (12 tablas + 3 de auditoría y reportes), integridad referencial y lógica en la base de datos. |
| **SQL procedimental** | Procedimientos almacenados, funciones (UDF), triggers y eventos programados. |
| **DCL** (`CREATE USER`, `GRANT`) | Seguridad por roles con privilegios mínimos. |
| **DBeaver CE** | Cliente usado para desarrollar y probar los scripts. |

## Funciones clave

<img src="docs/assets/features.svg" alt="Tablas, procedimientos, seguridad por rol y triggers con eventos" width="100%"/>

<details>
<summary><b>Ver todas las funciones</b></summary>

- **Esquema relacional de 12 tablas:** socios, municipios, fincas, tipos de ganado, ganado, veterinarios, vacunas, vacunación, producción de leche, empleados, alimentos y alimentación. Incluye datos de ejemplo.
- **4 procedimientos almacenados** con validaciones:
  - `sp_RegistrarProduccionLeche`: solo hembras de tipo lechero, por código de arete.
  - `sp_ActualizarSalarioEmpleado`: aumento porcentual.
  - `sp_TrasladarGanadoFinca`: cambia el animal de finca.
  - `sp_RegistrarVacunacion`: registra la dosis aplicada.
- **4 funciones:** edad del animal en meses, litros totales de una finca en un rango de fechas, peso promedio por raza y número de animales por socio.
- **4 usuarios con privilegios por rol:**
  - `usuario_admin`: todo.
  - `usuario_veterinario`: consulta ganado y fincas, y registra vacunas.
  - `usuario_operador`: producción, alimentación y ganado.
  - `usuario_rrhh`: solo empleados y salarios.
- **4 triggers:** peso biológico válido (1-1500 kg) al insertar y al actualizar, auditoría automática de los aumentos de salario y bloqueo de revacunación antes de 30 días.
- **2 eventos programados:** depuración mensual de la auditoría de salarios con más de 6 meses (con bitácora) y cierre semanal de la producción de leche por finca.

</details>

## Evidencias

Cada script termina con su propia sección de pruebas, y el resultado esperado está anotado en comentarios. Por ejemplo, en `3_Funciones.sql`:

```sql
SELECT fn_TotalLitrosFinca(1, '2026-01-01', '2026-12-31') AS litros_finca_1; -- 58.20
SELECT fn_PromedioPesoPorRaza('Holstein') AS peso_promedio_holstein;        -- 450.00
SELECT fn_ContarGanadoPorSocio(1) AS animales_socio_1;                      -- 1
```

También hay casos negativos comentados que deben fallar con el mensaje de validación:

```sql
-- CALL sp_RegistrarProduccionLeche('A002', '2026-03-01', 10.00);  -- no es Hembra/Lechero
-- CALL sp_TrasladarGanadoFinca(1, 99);                            -- finca inexistente
-- CALL sp_RegistrarVacunacion('A001', 'Fiebre Aftosa', 1, 'Repetido');  -- < 30 días: lo bloquea el trigger
```

## Instalación y uso

Requiere MySQL 8 (o compatible) con el programador de eventos activo. Los archivos se ejecutan **en orden**, porque cada uno depende del anterior:

```bash
git clone https://github.com/Eidan210/ASOGASINGA.git
cd ASOGASINGA
mysql -u root -p < 1_Estructura_Base_Inserts.sql
mysql -u root -p < 2_Procedimientos_Almacenados.sql
mysql -u root -p < 3_Funciones.sql
mysql -u root -p < 4_Usuarios_Privilegios.sql
mysql -u root -p < 5_Triggers_Eventos.sql
```

> Las contraseñas de los usuarios de `4_Usuarios_Privilegios.sql` son de ejemplo: cámbialas antes de usar los scripts fuera de un entorno de práctica.

| Archivo | Contenido |
| :--- | :--- |
| `1_Estructura_Base_Inserts.sql` | Base de datos, 12 tablas e inserts de ejemplo |
| `2_Procedimientos_Almacenados.sql` | 4 procedimientos con validaciones y pruebas |
| `3_Funciones.sql` | 4 funciones con pruebas |
| `4_Usuarios_Privilegios.sql` | 4 usuarios y sus `GRANT` |
| `5_Triggers_Eventos.sql` | Tablas de auditoría, 4 triggers y 2 eventos |

<img src="docs/assets/flow.svg" alt="Orden de ejecución: estructura, procedimientos, funciones, usuarios, triggers y eventos" width="100%"/>

## Aprendizajes

- **Llevar reglas de negocio a la base de datos:** validaciones en procedimientos y triggers que se cumplen sin importar qué aplicación escriba los datos.
- **Auditar cambios automáticamente** con un trigger `AFTER UPDATE` que guarda el salario anterior, el nuevo y la diferencia.
- **Automatizar mantenimiento** con eventos: depuración de auditoría y cierres semanales sin intervención manual.
- **Aplicar el principio de mínimo privilegio:** cada usuario recibe solo `SELECT`, `INSERT`, `UPDATE` o `EXECUTE` sobre lo que su rol necesita.
- **Respetar el orden de dependencias:** tablas antes que llaves foráneas, y procedimientos antes que los `GRANT EXECUTE`.

<div align="center">
<br/>
<sub>Desarrollado por <b>Eidan Alexander Carreño Cuadros</b> (<a href="https://github.com/Eidan210">@Eidan210</a>) · Campuslands · <a href="https://eidan210.github.io/portafolio-junior/">Ver mi portafolio</a></sub>
</div>

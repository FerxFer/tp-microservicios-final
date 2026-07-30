\#  TP Final - Ecosistema de Microservicios con Spring Cloud



\##  Descripción



Trabajo práctico final que implementa un ecosistema de microservicios utilizando Spring Boot y Spring Cloud.



\### Servicios



| Servicio | Puerto | Descripción |

|---|---|---|

| \*\*config-server\*\* | 8888 | Centraliza la configuración desde un repositorio Git |

| \*\*eureka-server\*\* | 8761 | Registro y descubrimiento de servicios |

| \*\*product-service\*\* | 8082 | Gestión de productos (CRUD) |

| \*\*customer-service\*\* | 8081 | Gestión de clientes + integración con product-service |



\---



\##  Arquitectura

              ┌─────────────────┐
              │ Repo Git remoto │ (archivos .yml de config)
              └────────┬────────┘
                       │
              ┌────────▼────────┐
              │ config-server   │ :8888
              └────────┬────────┘
       ┌───────────────┼───────────────┐
       │               │               │
┌──────▼──────┐  ┌─────▼──────┐ ┌──────▼───────┐
│ eureka-srv  │  │ customer   │ │    product   │
│ :8761       │◄─┤ service    │ │    service   │
└─────────────┘  │ :8081      │ │    :8082     │
▲ ▲              └─────┬──────┘ └──────▲────────┘
│ │                    │               │
│ │    Feign Client    │               │
│ └──────────────-----─┘               │
│                                      │
└──────────────────────────────────────┘





\---



\##  Tecnologías



| Tecnología | Versión |

|---|---|

| Java | 21 |

| Spring Boot | 4.1.0 |

| Spring Cloud | 2025.1.2 |

| MySQL | 8.0 |

| Maven | 3.9+ |



\---



\##  Dependencias principales



\- Spring Boot Starter Web

\- Spring Boot Starter Data JPA

\- Spring Cloud Config Server / Client

\- Spring Cloud Netflix Eureka Server / Client

\- Spring Cloud OpenFeign

\- MySQL Connector

\- Spring Boot Actuator



\---



\##  Configuración



\### Variables de entorno



```bash

MYSQL\_PASSWORD=tu\_contraseña



CREATE DATABASE customer\_db;

CREATE DATABASE productos\_db;



Orden de arranque

IMPORTANTE: Respetar este orden para evitar errores.



Orden	Servicio	Comando

1	config-server	mvn spring-boot:run

2	eureka-server	mvn spring-boot:run

3	product-service	mvn spring-boot:run

4	customer-service	mvn spring-boot:run 



Endpoints

Customer Service (puerto 8081)

Método	URL	Descripción

GET	/clientes	Listar todos los clientes

GET	/clientes/{id}	Obtener cliente por ID

GET	/clientes/{id}/productos	Obtener cliente con sus productos

POST	/clientes	Crear cliente

PUT	/clientes/{id}	Actualizar cliente

DELETE	/clientes/{id}	Eliminar cliente

Product Service (puerto 8082)

Método	URL	Descripción

GET	/api/productos	Listar todos los productos

GET	/api/productos/{id}	Obtener producto por ID

GET	/api/productos/cliente/{clienteId}	Productos por cliente

POST	/api/productos	Crear producto

PUT	/api/productos/{id}	Actualizar producto

DELETE	/api/productos/{id}	Eliminar producto



URLs útiles

Servicio	URL

Eureka Dashboard	http://localhost:8761

Config Server	http://localhost:8888

Customer Service	http://localhost:8081

Product Service	http://localhost:8082



Ejemplo de uso

1\. Crear cliente

POST http://localhost:8081/clientes

Content-Type: application/json



{

&#x20;   "nombre": "Ana Martínez",

&#x20;   "documento": "11223344",

&#x20;   "email": "ana@email.com",

&#x20;   "saldo": 5000.00

}



2\. Crear producto

POST http://localhost:8082/api/productos

Content-Type: application/json



{

&#x20;   "nombre": "Laptop Gamer",

&#x20;   "precio": 1500.00,

&#x20;   "clienteId": 1

}



3\. Obtener cliente con productos (Flujo completo)



GET http://localhost:8081/clientes/1/productos



respuesta:



{

&#x20;   "cliente": {

&#x20;       "id": 1,

&#x20;       "nombre": "Ana Martínez",

&#x20;       "email": "ana@email.com",

&#x20;       "saldo": 5000.00

&#x20;   },

&#x20;   "productos": \[

&#x20;       {

&#x20;           "id": 1,

&#x20;           "nombre": "Laptop Gamer",

&#x20;           "precio": 1500.0,

&#x20;           "clienteId": 1

&#x20;       }

&#x20;   ]

}



tp-microservicios-final/

├── config-server/          # Servidor de configuración

├── eureka-server/          # Servidor de descubrimiento

├── product-service/        # Servicio de productos

├── customer-service/       # Servicio de clientes

└── tp-config-repo/         # Archivos de configuración (copia local)



Manejo de errores

Error	Código	Respuesta

Cliente no encontrado	404	"Cliente no encontrado con ID: X"

Error interno	500	"Error interno del servidor"



Repositorios

Repositorio	URL

Config Server	https://github.com/tu-usuario/tp-microservicios-final/tree/main/config-server

Eureka Server	https://github.com/tu-usuario/tp-microservicios-final/tree/main/eureka-server

Product Service  	https://github.com/tu-usuario/tp-microservicios-final/tree/main/product-service

Customer Service	https://github.com/tu-usuario/tp-microservicios-final/tree/main/customer-service

Configuración	  https://github.com/tu-usuario/tp-config-repo





Autor: Fernando R.





GitHub: FerxFer



Fecha de entrega

31 de Julio de 2026










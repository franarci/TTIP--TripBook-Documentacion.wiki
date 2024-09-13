# Caso de uso:Inscribir un usuario a un viaje 



![Diagrama sin título](https://github.com/user-attachments/assets/62598396-c978-4bbe-b702-bd441a97119d)

# Frontend

AllTrips: Es el componente encargado de pedir la lista de todos los viajes disponibles al servicio TripService y pasarsela a Trips.

Trips: Es el componente encargado de renderizar la lista de viajes.

TripCard: Es el componente encargado de mostrar una información basica de un viaje. 

DialogCustom: Es el componente encargado de renderizar un modal para confirmar la inscripcion a un viaje y comunicarse con TripService para persistir la inscripcion al viaje.

TripService: Es el servicio encargado de comunicarse con el backend, solicitar la lista de viajes y realizar la inscripcion a un viaje

# Backend
TripUserController: Es el encargado de exponer el endpoint para inscribir un usuario a un viaje, llamando a TripUserService.

TripUserService: Es el servicio encargado de persistir una entidad de TripUser a la base de datos por medio de TypeORM.

TypeORM: Es la ORM utilizada para comunicarse con la base de datos.

MySQL: Es el servidor de base de datos que persiste la información de los viajes.
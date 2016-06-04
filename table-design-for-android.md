create table 



table list



### routes

Liste des lignes des autobus 

| Attribut | Type de données | Contrainte | Commentaires | 4:0 |
| --- | --- | --- | --- | --- |
| route_id| varchar(3) | 2:2 | Numéro de ligne  | 4:2 |
| route_name | varchar2(50) | 2:3 | nom | 4:3 |


    create table routes (route_id integer,route_name text);



### route_directions


| Attribut | Type de données | Contrainte | Commentaires | 4:0 |
| --- | --- | --- | --- | --- |
| route_id | varchar(3) | 2:2 | 3:2 | 4:2 |
| direction_id | varchar(1)| 2:3 | 3:3 | 4:3 |
| trip_headsign | varchar2(50)| Destination du voyage | 3:4 | 4:4 |

    create table route_directions(route_id text, direction_id text, trip_headsign text);

### stops
Liste des arrêts d’autobus


| Attribut | Type de données | Contrainte | Commentaires | 4:0 |
| --- | --- | --- | --- | --- |
| stop_code | varchar2(5) | 2:3 | Numéro de l’arrêt | 4:3 |
| stop_name| varchar2(50) | 2:4 | Description de l’arrêt | 4:4 |


    create table stops( stop_code text, stop_name text);


### route_stops	

		

| Attribut | Type de données | Contrainte | Commentaires | 4:0 |
| --- | --- | --- | --- | --- |
| route_id | varchar2(3) | 2:2 | Numéro de ligne | 4:2 |
| direction_id | varchar2(1) | 2:3 | direction 0,1 | 4:3 |
| stop_code | varchar2(5) | 2:4 | Numéro de l’arrêt | 4:4 |
| stop_sequence | number(3) | 2:5 | Séquence de l’arrêt | 4:5 |

    create table route_stops( route_id text, direction_id text, stop_code text, stop_sequence integer);




### stop_times
service_id = '16M_S'

| Attribut | Type de données | Contrainte | Commentaires | 4:0 |
| --- | --- | --- | --- | --- |
| route_id | varchar2(3) | 2:2 | Numéro de ligne | 4:2 |
| direction_id | varchar2(1) | 2:3 | direction 0,1 | 4:3 |
| stop_code | varchar2(5) | 2:4 | Numéro de l’arrêt | 4:4 |
| stop_sequence | number(3) | 2:5 | Séquence de l’arrêt | 4:5 |
| arrival_time | varchar(10) | 2:6 | 3:6 | 4:6 |
| service_id| varchar(10) | 2:7 | 3:7 | 4:7 |

    create table stop_times( route_id text, direction_id text, stop_code text, stop_sequence integer, arrival_time text, service_id text);


drop table routes;
drop table route_directions;
drop table stops;
drop table route_stops;
drop table stop_times;
create table routes (route_id integer,route_name text);
create table route_directions(route_id text, direction_id text, trip_headsign text);
create table stops( stop_code text, stop_name text);
create table route_stops( route_id text, direction_id text, stop_code text, stop_sequence integer);
create table stop_times( route_id text, direction_id text, stop_code text,service_id text, arrival_time text,stop_sequence integer );


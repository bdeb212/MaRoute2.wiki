# table design (android version)


table list



### routes

Liste des lignes des autobus 

| Attribut | Type de données | Contrainte | Commentaires | 4:0 |
| --- | --- | --- | --- | --- |
| route_id| varchar2(3) | 2:2 | Numéro de ligne  | 4:2 |
| route_name | varchar2(50) | 2:3 | nom | 4:3 |




### route_directions


| Attribut | Type de données | Contrainte | Commentaires | 4:0 |
| --- | --- | --- | --- | --- |
| route_id | varchar(3) | 2:2 | 3:2 | 4:2 |
| direction | varchar(1)| 2:3 | 3:3 | 4:3 |
| trip_headsign | varchar2(50)| Destination du voyage | 3:4 | 4:4 |



### stops
Liste des arrêts d’autobus


| Attribut | Type de données | Contrainte | Commentaires | 4:0 |
| --- | --- | --- | --- | --- |
| stop_id | varchar2(8)| 2:2 | Identificateur STM de l’arrêt | 4:2 |
| stop_code | varchar2(5) | 2:3 | Numéro de l’arrêt | 4:3 |
| stop_name| varchar2(50) | 2:4 | Description de l’arrêt | 4:4 |










### route_stops	

		

| Attribut | Type de données | Contrainte | Commentaires | 4:0 |
| --- | --- | --- | --- | --- |
| route_id | varchar2(3) | 2:2 | Numéro de ligne | 4:2 |
| direction_id | varchar2(1) | 2:3 | direction 0,1 | 4:3 |
| stop_code | varchar2(5) | 2:4 | Numéro de l’arrêt | 4:4 |
| stop_sequence | number(3) | 2:5 | Séquence de l’arrêt | 4:5 |
| 0:6 | 1:6 | 2:6 | 3:6 | 4:6 |
| 0:7 | 1:7 | 2:7 | 3:7 | 4:7 |



create table route_stops(
route_id varchar2(3),
direction_id varchar2(1),
stop_code varchar2(10),
stop_sequence number(3));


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


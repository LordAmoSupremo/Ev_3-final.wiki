Para eliminar de forma correcta cualquier registro de nuestra base de datos, lo debemos de hacer por orden, por ejemplo:

- Si ya hemos creado un paciente, lo podemos eliminar siempre y cuando aun no hayamos creado la cita.
- Si ya hemos creado un doctor, de igual manera lo podemos eliminar siempre y cuando aun no hayamos creado la cita.
- Ahora, si ya ha sido creada la cita, para eliminar de forma correcta tanto pacientes como doctores, primero hay que eliminar la cita, ya que esta usa 
  como llaves foráneas el ID del paciente y el ID del doctor, por lo que si intentamos borrar cualquiera de estos antes que la cita, nos marcara error y se 
  cerrara el programa
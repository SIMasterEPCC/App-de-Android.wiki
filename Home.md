# App-de-Android

En este repositorio tenemos la aplicación de Android desarrollada para el proyecto de la asignatura. Realizar una aplicación de Android puede ser compleja, pero vamos a definir cuatro conceptos claves para la comprensión del proyecto:

- AndroidManifest: es un fichero de configuración. Podemos configurar las actividades que tiene nuestra aplicación, los permisos que necesita para la ejecución, etc.

- Activity: en principio, podemos decir que todas las pantallas de una aplicación son actividades, aunque existen otras variaciones (como el uso de fragments). En nuestra aplicación solo tenemos una pantalla, por lo tanto, tenemos una única actividad.

- Adapter: es una especie de puente que nos permite conectar una representación de nuestro dominio en los elementos de una interfaz gráfica. Por ejemplo: un cuadro de texto de la parte derecha de la pantalla tiene que contener el nombre de la persona.

- Model: representación  de nuestro dominio. En nuestro caso si estamos trabajando con medidas de temperatura y humedad vamos a tener modelos que contengan dicha información.

- Retrofit: una librería que nos permite realizar de forma muy cómoda peticiones HTTP desde Android.

- Build.gradle: encardo de gestionar la compilación de la aplicación. En él añadimos la dependencias de librerías necesarias para realizar el proyecto.

- Resources: en esta carpeta encontramos los distintos recursos de nuestra aplicacion. 
  -  Un Layout es un elemento que representa el diseño de la interfaz de usuario de componentes gráficos como una actividad, fragmento o widget.
  - Un drawable es un tipo de recurso que puede ser dibujado por pantalla. En nuestro caso imágenes.
  - ...
  

## Sobre la APP

### Actividad principal

En primer lugar seteamos la interfaz de la pantalla y buscamos las vistas para poder utilizar desde la actividad:

```java
setContentView(R.layout.activity_main);

list = (RecyclerView) findViewById(R.id.list);
swipeRefreshContainer = (SwipeRefreshLayout) findViewById(R.id.swipe_refresh_container);
```

Después realizamos la petición a la API para obtener los valores de temperatura y humedad del servidor:

```java
private void doRequest() {
        ApiService apiService = ApiClient.createRetrofitService(ApiService.class, ApiService.END_POINT);
        Call<Medidas> aa = apiService.getMedidas();
        aa.enqueue(new Callback<Medidas>() {
            @Override
            public void onResponse(Call<Medidas> call, Response<Medidas> response) {
                showMedidas(response.body());
                swipeRefreshContainer.setRefreshing(false);
            }

            @Override
            public void onFailure(Call<Medidas> call, Throwable t) {
                t.printStackTrace();
                Toast.makeText(MainActivity.this, "An error has ocurred", Toast.LENGTH_SHORT).show();
            }
        });
    }
```
Si la llamada se ha realizado bien mostramos las medidas y si no, mostramos un mensaje de error.

```java
private void showMedidas(Medidas medidas) {
        MedidasAdapter adapter = new MedidasAdapter(medidas);
        LinearLayoutManager layoutManager = new LinearLayoutManager(this, LinearLayoutManager.VERTICAL, false);
        list.setHasFixedSize(true);
        list.setLayoutManager(layoutManager);
        list.setAdapter(adapter);
    }
```

El swipeRefreshLayout nos permite actualizar la información haciendo swipe desde la parte superior de la pantalla.

### Adapter

En el adapter simplemente seteamos la lista de elementos que van a mostrarse por pantalla. El adapter obtendrá la información de un elemento y la distribuirá entre los elementos de la interfaz.

```java
@Override
    public ListHolder onCreateViewHolder(ViewGroup parent, int viewType) {
        View view = LayoutInflater.from(parent.getContext()).inflate(R.layout.item, parent, false);
        return new ListHolder(view);
    }

    @Override
    public void onBindViewHolder(ListHolder holder, int position) {
        holder.bind(items.get(position));
    }
```

```java
 public static class ListHolder extends RecyclerView.ViewHolder {

        TextView date;
        TextView device;
        TextView temperature;
        TextView humidity;

        public ListHolder(View itemView) {
            super(itemView);
            date = (TextView) itemView.findViewById(R.id.date);
            device = (TextView) itemView.findViewById(R.id.device);
            temperature = (TextView) itemView.findViewById(R.id.temperature);
            humidity = (TextView) itemView.findViewById(R.id.humidity);
        }

        public void bind(Medida item) {
            date.setText(String.valueOf(item.getFecha()));
            device.setText(String.valueOf(item.getDispositivo()));
            temperature.setText(String.valueOf(item.getTemperatura()));
            humidity.setText(String.valueOf(item.getHumedad()));
        }
    }
```

### Models

Los modelos son representación en objetos de java del contenido de la API. En nuestro caso, en el servidor tenemos una medida con los campos: temperatura, humedad, dispositivo y fecha, pues nuestra representación quedaría así:

```java
public class Medida {

    @SerializedName("Temperatura")
    @Expose
    private Integer temperatura;

    @SerializedName("Fecha")
    @Expose
    private String fecha;

    @SerializedName("Dispositivo")
    @Expose
    private Integer dispositivo;

    @SerializedName("Humedad")
    @Expose
    private Integer humedad;

    ...
```

Las anotaciones puestas en cada atributo es para que a la hora de realizar la petición HTTP se puedan parsear los campos del JSON y se rellene cada atributo con el valor correspondiente.

### Petición a la API

Por último, para realizar la petición HTTP, creamos un cliente REST y definimos las peticiones que queremos realizar en una interfaz.

```java
public class ApiClient {

    private ApiClient() {
        super();
    }

    public static <T> T createRetrofitService(final Class<T> clazz, final String endPoint) {
        Retrofit retrofit = new Retrofit.Builder()
                .baseUrl(endPoint)
                .addConverterFactory(GsonConverterFactory.create())
                .build();

        return retrofit.create(clazz);
    }
    
}
```

```java
public interface ApiService {

    String END_POINT = "http://158.49.112.86:1521/";

    @GET("medidas")
    Call<Medidas> getMedidas();

}
```

### Dependencias necesarias (en el fichero gradle del modulo app):

```gradle
    compile 'com.android.support:appcompat-v7:25.0.1'
    compile 'com.android.support:recyclerview-v7:25.0.1'  // Lista.
    compile 'com.android.support:cardview-v7:25.0.1'      // Cards (elemento de diseño que usamos para mostrar cada elemento)
    compile 'com.squareup.retrofit2:retrofit:2.2.0'       // Cliente REST
    compile 'com.squareup.retrofit2:converter-gson:2.1.0' // Lo utiliza el cliente REST para parsear el JSON
```
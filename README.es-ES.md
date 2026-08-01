

twitter
=======

un cliente simple de Twitter para iOS


## Uso

La primera vez que abras la aplicación, deberás iniciar sesión con tu cuenta de Twitter usando OAuth.

![splash screen](https://dl.dropboxusercontent.com/u/3992486/app_screenshots/twitter/sign_in.png)
![Twitter OAuth page](https://dl.dropboxusercontent.com/u/3992486/app_screenshots/twitter/twitter_oauth_page.png)

revisa tu flujo actual de tuits

![home view controller](https://dl.dropboxusercontent.com/u/3992486/app_screenshots/twitter/home_view_controller.png)

obtén algunos detalles de cada tuit

![tweet details in full screen](https://dl.dropboxusercontent.com/u/3992486/app_screenshots/twitter/tweet_detail.png)
![tweet details in full screen](https://dl.dropboxusercontent.com/u/3992486/app_screenshots/twitter/tweet_detail_w_actions.png)

responde a un tuit o agrega uno nuevo

![reply to a tweet](https://dl.dropboxusercontent.com/u/3992486/app_screenshots/twitter/reply_tweet.png)
![write a tweet, but there's a limit!](https://dl.dropboxusercontent.com/u/3992486/app_screenshots/twitter/reply_tweet_error.png)



## Registros de Decisiones de Arquitectura (ADRs)

¿[No has escuchado hablar de un ADR antes?](http://thinkrelevance.com/blog/2011/11/15/documenting-architecture-decisions)

Este cliente simple de Twitter está construido principalmente con componentes nativos de UIKit de iOS.

#### Sin storyboard y usos selectivos de Interface Builder

Ahora que me siento más cómodo definiendo, componiendo y manejando subclases de UIView en código, usar Interface Builder parece un poco engorroso. Las oportunidades limitadas para conectar o ver la configuración de los componentes le dan una ligera ventaja a los diseños en código.
Aunque me gusta la portabilidad y reutilizabilidad de los diseños en código, creo que puede ser más rápido y fácil usar Interface Builder. Interface Builder tiene la herramienta de resolución de problemas de restricciones, lo cual es una gran ventaja.


#### NSLayoutConstraints & [UIView initWithFrame]

Tuve que aprender a usar restricciones para manejar correctamente el diseño de los elementos en cada celda de tuit. Sin embargo, comencé usando [UIView initWithFrame] para distribuir los componentes. Al principio, hice varias suposiciones incorrectas sobre la ubicación y el tamaño de UITextView. Estas suposiciones resultaron ser malas y no fueron muy fáciles de eliminar.
Reconstruí UITextView usando restricciones para el diseño. El uso de restricciones solucionó problemas con el diseño de TweetCell, los cálculos de heightForCellAtIndexPath en HomeTableViewController y el diseño de TweetDetailViewController.

Al usar NSLayoutConstraints, comencé utilizando [NSLayoutConstraint constraintWithVisualFormat], que es mucho más fácil de leer que [NSLayoutConstraints constraintWithItem]. Convertí algunas a constraintWithItem porque es más fácil componer restricciones similares con componentes o valores variables. He encontrado que en los casos donde quieras construir restricciones que relacionen más de 2 UIView, entonces [constraintWithVisualFormat] es la forma de proceder. Si solo necesitas establecer restricciones de ancho o alto o relacionar 2 UIView, entonces [constraintWithItem] es tu amigo.


#### No usar celdas reutilizables hace que el desplazamiento de UITableView sea lento

No usar las celdas reutilizables de UITableView fue un truco para sortear todos los problemas que surgían al reutilizar una celda con un diseño diferente. Específicamente, el encabezado de retuit se reutilizaba para una celda sin retuit; se vería feo y los cálculos de altura estarían mal. Al corregir la mezcla de frames codificados en duro y restricciones (discutido arriba en NSLayoutConstraints), y agregando un `[TweetCell clearUnused subviews]`, pude solucionar ese problema.
El desplazamiento en la aplicación es notablemente más suave y rápido con las celdas reutilizables.


#### OAuth1 & AFNetworking

Twitter actualmente no soporta la especificación OAuth2, por lo que solo podemos conectarnos usando OAuth1. AFNetworking 2.0 no soporta AFOAuth1Client, por lo que (@timothy1ee, quien escribió el código de OAuth que estoy usando) se vio obligado a usar AFNetworking 1.3 en su lugar. Podría haber actualizado AFNetworking a 2.0 y usar BDBOAuth1Client en su lugar, pero decidí simplemente quedarme con el código proporcionado.


#### Manejo de eventos táctiles

Quería manejar los eventos táctiles en los propios UIImageView (los botones de respuesta, retuit y favorito), pero no pude lograr que el UIGestureRecognizer se disparara en mi delegado UITableCellView. En su lugar, opté por capturar todos los eventos de gestos en toda la celda y luego calcular el área del botón clickeado.
Esto se volvió aún más difícil cuando quise manejar la selección de la celda para cargar TweetDetailViewController. Tuve que manejar la selección de TweetCell mediante el paso de mensajes desde el controlador en TweetCell.


#### Jerarquía de TweetView

Decidí separar la creación y configuración de las subvistas de TweetCell en una clase aparte para mayor portabilidad; quería reutilizar el código en la Vista de Detalle. Pero, la Vista de Detalle es ligeramente diferente; el diseño de los mismos componentes varía y hay subvistas adicionales que agregar.
Creé subclases de TweetView en ShortTweetView y FullTweetView, para ser usadas por TweetCell y DetailView, respectivamente. Esto me permitió compartir gran parte de la configuración y organización, mientras que cada una mantuvo su propio diseño y comportamiento único.
Esta jerarquía de vistas fue genial cuando quise agregar la actualización de los conteos de retuits y favoritos al hacer clic en los botones de favorito y retuit. Solo tuve que anular los métodos predeterminados setRetweet y setFavorited de la superclase, llamar a la implementación de la superclase y agregar el método extra `updateCountLabelsWithTweet` de la subclase.

```ObjectiveC
- (void)setRetweeted:(BOOL)retweeted
{
    [super setRetweeted:retweeted];
	[self updateCountLabelsWithTweet:super.tweet];
}
```


#### Envolver solicitudes HTTP en un bloque mutex síncrono

Decidí solucionar el desplazamiento infinito cargando un nuevo conjunto de tuits y agregándolos al TableViewDataSource, un arreglo de tuits al cual el TableViewController mantenía una referencia. Para disparar la solicitud, miré el índice de la celda que estaba siendo cargada por UITableView. Verifiqué que el índice estuviera dentro de un rango.
El problema con este enfoque es que hará que se disparen muchas solicitudes a la vez. Todo lo que tienes que hacer es desplazarte lo suficientemente rápido, la mayoría de las celdas en ese rango se cargarán y para cada una se disparará una nueva solicitud.
La solución que utilicé fue crear una propiedad atómica de clase para sincronizar el bloque de inicio de nuevas solicitudes HTTP entre hilos (o al menos solicitudes de UITableViewDelegate para nuevas celdas).
Esta fue mi primera incursión en la programación asíncrona en ObjectiveC. Realmente fue muy fácil.

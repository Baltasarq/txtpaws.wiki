<h2>Prefacio</h2>

Este documento explica c&oacute;mo manejar el software <b>txtPAWS</b>. txtPAWS suele
utilizarse, sobre todo, en Paguagl&uacute;s y en Supergl&uacute;s ... si est&aacute;s utilizando el
editor de Supergl&uacute;s, entonces, &iexcl;no busques m&aacute;s!, ya est&aacute; utilizando txtPAWS,
porque Supergl&uacute;s se encarga de llamarlo de manera transparente para compilar tu
aventura.
<br>


<i>Baltasar. <a href="mailto:baltasarq@gmail.com">baltasarq@gmail.com</a></i>
<p>
<strong>NOTA</strong>: Este documento trata s&oacute;lo sobre txtPAWS: no esperes
aprender a hacer aventuras en PAWS con &eacute;l.
</p>


<p>
</p>


<h2>Para empezar r&aacute;pidamente ...</h2>



<p>
txtPAWS permite definir identificadores (otro nombre es <i>etiquetas</i>,
usa el que prefieras)
para evitar tener que recordar
qu&eacute; n&uacute;mero era qu&eacute; localidad, objeto ... etc. Se puede
utilizar ese identificador en lugar del n&uacute;mero, en cualquier lugar donde antes
se utilizaba ese n&uacute;mero.
</p>


<p>
A la hora de definir una localidad, o un objeto, o un mensaje en SCE PAWS,
puede aprovecharse para definir un nuevo identificador. Por ejemplo:
</p>


<p>
<code>
<br>


/LTX
<br>


/0 = lIntro
<br>


&iexcl;Bienvenido a CutreAventura! ... divi&eacute;rtete ,,,
<br>


/1 = lCasa
<br>


Una casa ...
<br>



<br>


/2 = lBosque(bosque.jpg, bosque.mod)
<br>


Un bosque oscuro y tenebroso ...
<br>



<br>


/3 = lPozo(pozo.jpg)
<br>


Un pozo oscuro y tenebroso ...
<br>



<br>


/4 = lPrado(prado.mod)
<br>


Un verde prado se extiende a tus pies.
<br>


Te sientes extasiado por la m&uacute;sica que
<br>


puede oirse brotando de un &aacute;rbol ...
<br>


; m&aacute;s cosas ...
<br>



<br>


/OTX
<br>


/1 = oLlave
<br>


; m&aacute;s cosas ...
<br>



<br>


/MSG
<br>


/1 = mCasa
<br>


S&iacute;, es una casa
<br>



<br>


/2 = mLlave
<br>


No puedes coger la llave, porque es rosa.
<br>


; m&aacute;s cosas ...
<br>



<br>


/PRO 0
<br>


EXAMINA CASA AT lCasa 
<br>


&nbsp;&nbsp;&nbsp;&nbsp;MESSAGE mCasa
<br>


&nbsp;&nbsp;&nbsp;&nbsp;DONE
<br>


COGE LLAVE PRESENT oLlave
<br>


&nbsp;&nbsp;&nbsp;&nbsp;MESSAGE mLlave
<br>


&nbsp;&nbsp;&nbsp;&nbsp;DONE
<br>



<br>


/PRO 1
<br>


_  _  AT lIntro
<br>


&nbsp;&nbsp;&nbsp;&nbsp;ANYKEY
<br>


&nbsp;&nbsp;&nbsp;&nbsp;GOTO lCasa
<br>


&nbsp;&nbsp;&nbsp;&nbsp;DESC
<br>


&nbsp;&nbsp;&nbsp;&nbsp;DONE


</code>
</p>


<p>
La forma definir identificadores (o etiquetas, como quieras llamarlos/as), por tanto,
es como sigue, aprovechando el indicador de n&uacute;mero
de &iacute;tem de SCE PAWS;
</p>


<p>
<code>
/n = id_localidad[([id_dibujo | id_sonido] [, [id_dibujo | id_sonido]])]
</code>
</p>


<p>
As&iacute;, si se trata de una localidad, existe la posibilidad de definir un gr&aacute;fico
y una m&uacute;sica para esa localidad, que aparecer&aacute;n instant&aacute;neamente en nuestra aventura,
al entrar en ella. El orden de declaraci&oacute;n de ese gr&aacute;fico o m&uacute;sica es
indiferente, ya que txtPAWS deduce que es un gr&aacute;fico o sonido seg&uacute;n su extensi&oacute;n.
As&iacute;, tambi&eacute;n es posible poner s&oacute;lo m&uacute;sica o s&oacute;lo gr&aacute;fico, o incluso nada
en absoluto, claro est&aacute;.
</p>


<p>
N&oacute;tese que txtPAWS sustituir&aacute; cualquier aparici&oacute;n del identificador en cualquier
situaci&oacute;n, as&iacute; que es mejor asegurarse de que el identificador no va a ser
utilizado en un mensaje, la descripci&oacute;n de la localidad ... Una forma de
asegurarse de esto es poni&eacute;ndole un prefijo, como se observa en el ejemplo de
arriba, a cada identificador: 'o' u 'obj' para los objetos, 'l' o 'loc' para las
localidades, 'm' o 'msg' para los mensajes ...
</p>


<p>
Es importante tener en cuenta que los identificadores son <b>globales</b>, es decir,
deben de ser &uacute;nicos. Por poner un ejemplo, no se le puede llamar a una localidad
"casa", y a un objeto o bandera "casa" ... txtPAWS avisar&aacute; con un error si esto
se produjera.
<br>


Por otra parte, tambi&eacute;n es necesario tener en cuenta que txtPAWS distingue
entre may&uacute;sculas y min&uacute;sculas.
</p>


<p>
En este ejemplo, los identificadores que se han colocado en lugar
de los n&uacute;meros, en las tablas de respuestas y las de procesos,
ser&aacute;n sustituidos de manera transparente por
los n&uacute;meros a los que se corresponden, quedando as&iacute;:
</p>


<p>
<code>
<br>


/PRO 0
<br>


EXAMINA CASA AT 1
<br>


&nbsp;&nbsp;MESSAGE 1
<br>


&nbsp;&nbsp;DONE
<br>


COGE LLAVE PRESENT 1
<br>


&nbsp;&nbsp;MESSAGE 2
<br>


&nbsp;&nbsp;DONE
<br>



<br>


/PRO 1
<br>


_  _  AT 0
<br>


&nbsp;&nbsp;&nbsp;&nbsp;ANYKEY
<br>


&nbsp;&nbsp;&nbsp;&nbsp;GOTO 1
<br>


&nbsp;&nbsp;&nbsp;&nbsp;DESC
<br>


&nbsp;&nbsp;&nbsp;&nbsp;DONE
</code>
</p>


<p>
Adem&aacute;s, al haberse definido gr&aacute;ficos y m&uacute;sica, ser&aacute; generado el fichero
de recursos correspondiente, de manera autom&aacute;tica. Si est&aacute;s utilizando
Supergl&uacute;s, eso quiere decir que s&oacute;lo debes preocuparte de que los ficheros
de m&uacute;sica y de gr&aacute;ficos
se encuentren en el mismo directorio que la aventura, y nada m&aacute;s.
</p>


<p>
</p>


<h2>Introducci&oacute;n</h2>



<p>
Esta documentaci&oacute;n deber&iacute;a acompa&ntilde;ar al programa txtPAWS. txtPAWS es un complemento
para Paguagl&uacute;s y Supergl&uacute;s. Si bien no es necesario utilizarlo para programar en
estos sistemas, (ya que &eacute;stos admiten formato SCE PAWS), es mucho m&aacute;s c&oacute;modo
puesto que facilita el trabajo enormemente.
</p>


<p>
Se trata, finalmente, de poder utilizar nombres de objetos, localidades y mensajes para
referirse a esos objetos en lugar de por sus n&uacute;meros de definici&oacute;n en
SCE PAWS. Tambi&eacute;n permite dividir un fichero SCE PAWS en trozos, haciendo
m&aacute;s manejable el c&oacute;digo.
</p>


<p>
Para saber m&aacute;s acerca de los t&eacute;rminos aqu&iacute; empleados, y sobre qu&eacute; es una
aventura conversacional, cons&uacute;ltese la web del
<a href="http://pagina.de/caad/">CAAD</a>
</p>


<p>
El formato de entrada es SCE PAWS (fichero *.sce), modificado, un fichero *.txp
</p>


<p>
La salida comprende:
</p>


<ol>



        <li><u>un fichero .sce</u> con comentarios seg&uacute;n las sustituciones. Cada
sustituci&oacute;n e inclusi&oacute;n de fichero que se realiza supone incluir un comentario
en el punto del programa en el que se produjo. As&iacute;:
    
    
    <p>
    <code>
#include objetos.txp<br>



EXAMI ANCHOA    PRESENT objAnchoa<br>



    &nbsp;&nbsp;MESSAGE msgAnchoa_desc<br>



    &nbsp;&nbsp;DONE<br>



    </code>
    <br>



Pasa a ser:
    <br>



    <code>
;#include objetos.txp<br>



...<br>



(contenido de objetos.txp)<br>



...<br>



EXAMI ANCHOA    PRESENT 5 ; sust(objAnchoa)<br>



MESSAGE 32 ; sust(msgAnchoa_desc)<br>



DONE
    </code>
    </p>


    
    
    <p>

        </p>


  </li>


  <li><u>un fichero .log</u>. Este fichero es s&oacute;lo informativo. En caso de
producirse un error, contiene la informaci&oacute;n de ese error. Contiene mucha otra
informaci&oacute;n incluso en caso de una compilaci&oacute;n correcta.
  </li>


</ol>



<p>
El fichero .sce generado no es exactamente igual al original, se recomienda
guardar siempre el fichero .txp, pues requerir&iacute;a bastante esfuerzo
(aunque ser&iacute;a posible) reconstruirlo.
</p>


<p>
</p>


<ul>



  <li>PawseZ:<br>



        <a href="http://www.geocities.com/TimesSquare/Fortress/9939/index.html">http://www.geocities.com/TimesSquare/Fortress/9939/index.html</a>
  </li>


  <li>Paguagl&uacute;s:<br>



        <a href="http://pagina.de/yokiyoki">http://pagina.de/yokiyoki</a>
  </li>


  <li>Supergl&uacute;s:<br>



        <a href="http://caad.mine.nu/superglus/">http://http://caad.mine.nu/superglus/</a>         
  </li>


  <li>PAWS y SCE PAWS:<br>



        <a href="http://www.yeandle.plus.com/advent/">http://www.yeandle.plus.com/advent/</a>
  </li>


</ul>



<p>
El formato de SCE, <i>pawcomp</i> y <i>pawint</i> son copyright de <u>Graham Yeandle</u>.
</p>


<p>
Un fichero SCE generado con txtPAWS o directamente escrito sin utilizar txtPAWS
sirve de entrada para al menos tres compiladores importantes:
</p>


<ol>



        <li>Paguagl&uacute;s/Supergl&uacute;s. Generan directamente c&oacute;digo .ulx, es decir, c&oacute;digo para la
m&aacute;quina Glulx. (Esta opci&oacute;n es muy recomendable). Son los compiladores para los
cu&aacute;les txtPAWS ha sido realizado.
        </li>


  <li>El compilador pawseZ de Zak, que genera c&oacute;digo inform a partir de un
archivo .sce. Esta opci&oacute;n podr&iacute;a ser recomendable, ya que inform puede generar
tanto ficheros .z5 (m&aacute;quina Z) como .ulx (m&aacute;quina Glulx). Sin embargo, el proyecto
pawseZ, pese a ser funcional, es un proyecto sin soporte actualmente.
        </li>


  <li>El de Graham Yeandle para MS-DOS, <i>pawcomp</i>. Genera un fichero .pdb que
se puede ejecutar con pawint (esta opci&oacute;n no es muy recomendable). <i>pawcomp y 
pawint</i> est&aacute;n limitados a aventuras en modo texto, de 32k, sin gr&aacute;ficos ni
sonidos, y con una apariencia, en general, bastante pobre.
  </li>


</ol>



<p>

</p>


<h2>Instrucciones de manejo</h2>


<br>



<h3>Ejecuci&oacute;n desde l&iacute;nea de comando</h3>



<p>
La ejecuci&oacute;n, independientemente del sistema, se hace de la siguiente forma:
</p>


<p>
<code>
$ txtpaws [-MAXNUMLOCS=n] [-INFORM] [-DEBUG] [-CLEAN] [-QUIET] [-MOTR] &lt;nombre_fichero&gt;
<br>


$ txtpaws [-I&lt;rutas_de_b&uacute;squeda_separadas_por_comas&gt;] [-o&lt;nombre_del_SCE_final&gt;] &lt;nombre_fichero&gt;
</code>
</p>


<p>
Por ejemplo, suponiendo una aventura en un archivo "legado.txp":
</p>


<p>
<code>
$ txtpaws legado.txp
<br>


$ txtpaws -MAXNUMLOCALIDADES=1024 legado.txp
</code>
</p>


<p>
Otro ejemplo, suponiendo una aventura en Inform en un archivo "abismo.txp":
</p>


<p>
<code>
$ txtpaws -INFORM abismo.txp
</code>

</p>


<p>
<code>txtPAWS</code> sin par&aacute;metros indica la sintaxis a utilizar.
</p>


<p>Opciones:</p>


<ul>



  <li><b>MAXNUMLOCALIDADES=x</b>: Se trata de indicar 
el m&aacute;ximo n&uacute;mero de localidades (x) que el
int&eacute;rprete de PAWS es capaz de tratar. Normalmente, este n&uacute;mero es, 
por defecto, 256. A la hora de escribir esta documentaci&oacute;n, tanto Paguagl&uacute;s,
como Supergl&uacute;s, como SCE Paws mantienen ese l&iacute;mite de localidades. Sin embargo,
tratando de no limitar la herramienta para el futuro, este l&iacute;mite es
modificable con la presente opci&oacute;n.
  </li>


  <li><b>INFORM</b>: Esta opci&oacute;n debe activarse si se emplea txtPAWS con Inform,
de manera que txtPAWS utiliza un "estilo" alternativo, considerando '!' como
car&aacute;cter de comentario, y poniendo ".inf" como extensi&oacute;n de salida al
fichero de la aventura en Inform.
  </li>


  <li><b>DEBUG</b>: Esta opci&oacute;n provoca que el programa genere
en el archivo final el n&uacute;mero de l&iacute;nea original en el
archivo TXP. Esto es de utilidad cuando se emplean macros en el
c&oacute;digo fuente, lo que obviamente desincroniza la
numeraci&oacute;n de l&iacute;neas del archivo original con el del
archivo final. Esto es importante para los entornos integrados, como
Supergl&uacute;s.
  </li>


  <li><b>QUIET</b>: S&oacute;lo es &uacute;til si se desea que no se
genere ning&uacute;n mensaje m&aacute;s all&aacute; que los necesarios.
Es decir, si la compilaci&oacute;n es un &eacute;xito, no se
generar&aacute; ning&uacute;n mensaje por pantalla. En otro caso, se
visualizar&aacute;n exclusivamente los mensajes de error.
  </li>


  <li><b>CLEAN</b>: La opci&oacute;n CLEAN impide que txtPAWS genere
todos los archivos de log. Esto puede ser &uacute;til para aquellos
usuarios que se pierden entre todos los archivos generados por txtPAWS.
Tambi&eacute;n puede ser &uacute;til en algunos casos en los entornos
integrados como Supergl&uacute;s.
  </li>


  <li><b>I</b>: La opci&oacute;n I permite especificar rutas donde
txtPAWS pueda encontrar los ficheros de recursos. Esto no es necesario
para que txtPAWS los cargue, sino para que coloque sus rutas correctas
en el fichero de recursos (.blc). Las rutas deben estar separadas por
comas, debiendo recordarse no incluir ning&uacute;n espacio.
  </li>


  <li><b>O/o</b>: La opci&oacute;n o (u 'O' may&uacute;scula) permite
especificar el nombre del archivo para el SCE final, incluyendo una
ruta [opcional] para el mismo. Esto se tiene en cuenta a la hora de
crear el fichero de recursos.
  </li>


</ul>



<b>NOTA</b>: <i>Si se est&aacute; utilizando Supergl&uacute;s, entonces no es necesario
invocar a txtPAWS, puesto que Supergl&uacute;s se encarga de hacerlo de manera
transparente al usuario</i>.
<p>
&nbsp;
</p>


<p>
</p>


<h3>Incluir otros ficheros</h3>



<p>
Para hacer esto, debe escribirse la siguiente l&iacute;nea, en el lugar donde se desea
que el fichero sea incluido.
</p>


<p>
<code>#include &lt;nomfich&gt;</code>
<br>


&oacute;
<br>


<code>#include "&lt;nomfich&gt;"</code>
</p>


<p>
Por ejemplo:
</p>


<p>
<br>


<code>#include sysmsg.txp</code>
<br>


<code>#include "/usr/includes/superglus/start.txp"</code>
<br>


<code>#include "c:\superglus\includes\start.txp"</code>
</p>


<p>
EL nombre del fichero no puede incluir espacios, si se emplea la primera forma
(sin comillas). Por otra parte, el nombre de fichero debe incluir toda la
informaci&oacute;n necesaria, incluso el
<i>path completo</i> si no est&aacute; en el mismo directorio, siendo en ese caso la
forma m&aacute;s aconsejada la segunda (con comillas). La palabra clave a utilizar
puede ser <code>##include</code> o <code>#include</code>.
<br>



&Eacute;sto permite factorizar el t&iacute;pico SCE dividido en secciones en varios ficheros
m&aacute;s manejables.
<br>



Tambi&eacute;n, dependiendo de la habilidad del programador, se podr&iacute;an definir
<i>librer&iacute;as</i>,
aunque hay que tener presente que las limitaciones de PAWS siguen siendo las
mismas, <code>#include</code> simplemente incluye un fichero de texto en la
l&iacute;nea en la que se encuentra.
</p>


<p>
<b>NOTA:</b> <i>Esta facilidad no es de demasiada utilidad si se est&aacute; usando
Supergl&uacute;s, ya que
el mismo editor divide el fichero en sus secciones (mensajes, localidades,
objetos ...)</i>.
</p>


<p>
</p>


<h3>Definici&oacute;n de identificadores</h3>



<h4>Introducci&oacute;n</h4>



Al comienzo del programa, antes de cualquier otra secci&oacute;n se puede hacer
cualquier definici&oacute;n, objeto, localidad o mensaje y NO se comprueba su validez.
Son total responsabilidad del programador. Esta secci&oacute;n se denomina <i>DEF</i>.
<p>
La sintaxis gen&eacute;rica es:
</p>


<p>
<code>#define [obj|flg|loc|msg|snd|msc|pic|grf|const|macro] identificador [=]
&lt;numero&gt; | "&lt;texto&gt;"</code>

</p>


<p>
Es posible utilizar <code>#define</code>, y <code>##define</code>, as&iacute; como
el signo igual, que es opcional.
<br>


Normalmente, al identificador o etiqueta se le asocia un n&uacute;mero, mientras
que en el caso concreto de una macro, se le asocia un texto.
</p>


<p>
Es importante tener en cuenta que los identificadores son <b>globales</b>, es decir,
deben de ser &uacute;nicos. Por poner un ejemplo, no se le puede llamar a una localidad
"casa", y a un objeto o bandera "casa" ... txtPAWS avisar&aacute; con un error si esto
se produjera.
<br>


Por otra parte, tambi&eacute;n es necesario tener en cuenta que txtPAWS distingue
entre may&uacute;sculas y min&uacute;sculas.
</p>


<p>
N&oacute;tese que tambi&eacute;n es posible, en el caso de localidades, objetos y mensajes,
definirlos s&iacute;mplemente utilizando el n&uacute;mero de PAWS, tal y como se explica en
la secci&oacute;n de comienzo. As&iacute;:
</p>


<p>
<code>
<br>


/LTX
<br>


/0 = locInicial
<br>


** Aventura **
<br>


/1 = locCasa
<br>


Una casa de ladrillos rojos se sit&uacute;a en frente de ti. Adem&aacute;s, puedes ver un
buz&oacute;n.
<code>
</code></code></p>


<p>
Esto definir&iacute;a <code>locInicial</code> y <code>locCasa</code> como localidades
con los identificadores 0 y 1, respectivamente.
</p>


<p>
Otro ejemplo sobre localidades:
</p>


<p>
<code>#define loc locInicial = 0</code>
</p>


<p>
En las secciones de objetos, localidades, procesos y mensajes, se pueden definir identificadores:
Se aconseja dejar l&iacute;neas de separaci&oacute;n con ';' (el comentario). As&iacute;:
</p>


<p>
<code>
/LTX<br>



/1<br>



...<br>



/21<br>



esta localidad es una cueva fr&iacute;a<br>



#define loc locCuevaFria 21<br>



;<br>



</code>
</p>


<p>
Se comprueba que es un id de localidad ('loc') definida dentro de la localidad, y que
el n&uacute;mero se corresponde con la localidad actual, para evitar errores.
</p>


<p>
El tutorial del ticket de PAWS se acompa&ntilde;a como ejemplo, con el nombre
<code>mt.txp</code>.
Varios otros proyectos est&aacute;n a tu disposici&oacute;n en la carpeta <code>/paguagls/prys</code>.
</p>


<p>



</p>


<h4>Definici&oacute;n de sustituciones en profundidad</h4>



<ul>



  
  
  <p></p>


  <li> obj = objeto<br>



Se define en la secci&oacute;n de objetos (OBJ), o en la secci&oacute;n de texto de objetos
(OTX). Permite referirse a un objeto (un n&uacute;mero de 0 a 255) mediante
un identificador.
    
    
    <p><code>
    <br>


/OBJ
    <br>


/0    1 1      _       _      candelabro _
    <br>


#define obj objCandelabro = 0
    </code></p>


    
    
    <p>
&Oacute;, tambi&eacute;n:
    </p>


    
    
    <p><code>
    <br>


/OBJ
    <br>


/0 = objCandelabro   1 1      _       _      candelabro _
    </code></p>


    
    
    <p>
&Oacute;, incluso:
    </p>


    
    
    <p><code>
    <br>


/OTX
    <br>


/0 = objCandelabro
    <br>


un candelabro.
    </code></p>


    
    
    <p>
M&aacute;s tarde, puede reemplazarse con:
    </p>


    
    
    <p><code>
    <br>


ENCIENDE CANDELABRO PRESENT objCandelabro
    <br>


&nbsp;&nbsp;MESSAGE msgCandelabro_encendido_desc
    <br>


&nbsp;&nbsp;DONE
    </code></p>


    
    
    <p>


    </p>


    
    
    <p></p>


  </li>


  <li> flg = bandera<br>



Se define en la secci&oacute;n de procesos (es el &uacute;nico tipo que se permite
definir en la secci&oacute;n de procesos). 
Permite referirse a un bandera (un n&uacute;mero de 0 a 255) mediante
un identificador.
    
    
    <p><code>
    <br>


/PRO 0
    <br>


#define flg flgPuerta_abierta = 80
    </code></p>


    
    
    <p>
M&aacute;s tarde, puede reemplazarse con:
    </p>


    
    
    <p><code>
    <br>


ABRE PUERTA AT locBiblio
    <br>


&nbsp;&nbsp;PRESENT objLlave
    <br>


&nbsp;&nbsp;EQ flgPuerta_abierta 1
    <br>


&nbsp;&nbsp;MESSAGE msgPuerta_abierta_desc
    <br>


&nbsp;&nbsp;DONE
    </code></p>


    
    
    <p>


    </p>


    
    
    <p></p>


  </li>


  <li> loc = localidad<br>



Se define en la secci&oacute;n de localidades. 
Permite referirse a un localidad (un n&uacute;mero de 0 a 255) mediante
un identificador.
    
    
    <p><code>
    <br>


/LTX
    <br>


/1
    <br>


#define loc locBiblio = 1
    <br>


La biblioteca de esta gran casa.
    </code></p>


    
    
    <p>
O, tambi&eacute;n:
    </p>


    
    
    <p><code>
    <br>


/LTX
    <br>


/1 = locBiblio
    <br>


La biblioteca de esta gran casa.
    </code></p>


    
    
    <p>
M&aacute;s tarde, puede reemplazarse con:
    </p>


    
    
    <p><code>
    <br>


ABRE PUERTA AT biblio
    <br>


&nbsp;&nbsp;PRESENT llave
    <br>


&nbsp;&nbsp;EQ flgPuerta_abierta 1
    <br>


&nbsp;&nbsp;MESSAGE msgPuerta_abierta_desc
    <br>


&nbsp;&nbsp;DONE
    </code></p>


    
    
    <p>


    </p>


    
    
    <p></p>


  </li>


  <li> msg = mensaje<br>



Se define en la secci&oacute;n de mensajes. 
Permite referirse a un mensaje (un n&uacute;mero de 0 a 2^31) mediante
un identificador.
    
    
    <p><code>
    <br>


/MTX
    <br>


/1 
    <br>


#define msg msgPuerta_abierta_desc 1
    <br>


Has abierto la puerta
    </code></p>


    
    
    <p>
M&aacute;s tarde, puede reemplazarse con:
    </p>


    
    
    <p><code>
    <br>


ABRE PUERTA AT biblio
    <br>


&nbsp;&nbsp;PRESENT llave
    <br>


&nbsp;&nbsp;EQ flgPuerta_abierta 1
    <br>


&nbsp;&nbsp;MESSAGE msgPuerta_abierta_desc
    <br>


&nbsp;&nbsp;DONE
    </code></p>


    
    
    <p>


    </p>


    
    
    <p></p>


  </li>


  <li> snd = sonido (se reproduce mediante el condacto <i>BEEP</i>)<br>



Se define en la secci&oacute;n denominada DEF (ya que no est&aacute; asociado ni
a una localidad ni a ninguna otra entidad).
    <br>


La zona DEF es la zona situada entre el comienzo del fichero y
la l&iacute;nea <code>/CTL</code>. Es decir, el comienzo del fichero.
Permite referirse a un sonido (un n&uacute;mero de 0 a 2^31) mediante
un identificador.
    
    
    <p><code>
    <br>


#define snd puerta_abriendose.mod = 0
    <br>


/CTL
    </code></p>


    
    
    <p>
M&aacute;s tarde, puede reemplazarse con:
    </p>


    
    
    <p><code>
    <br>


ABRE PUERTA AT locBiblio
    <br>


&nbsp;&nbsp;PRESENT objLlave
    <br>


&nbsp;&nbsp;EQ flgPuerta_abierta 1
    <br>


&nbsp;&nbsp;MESSAGE msgPuerta_abierta_desc
    <br>


&nbsp;&nbsp;BEEP puerta_abriendose.mod 0
    <br>


&nbsp;&nbsp;DONE
    </code></p>


    
    
    <p>


    </p>


    
    
    <p></p>


  </li>


  <li> msc = m&uacute;sica ambiental (se reproduce autom&aacute;ticamente al entrar en la localidad)<br>



Se define en la secci&oacute;n de localidades. 
Permite referirse a un fichero de m&uacute;sica asociado a una localidad (un n&uacute;mero de 0 a 255) mediante
un identificador.
    
    
    <p><code>
    <br>


/LTX
    <br>


/1 = locBiblio
    <br>


#define msc biblio.mod = 1
    <br>


La biblioteca de esta gran casa.
    </code></p>


    
    
    <p>
&Oacute;, tambi&eacute;n:
    </p>


    
    
    <p><code>
    <br>


/LTX
    <br>


/1 = locBiblio(biblio.mod)
    <br>


La biblioteca de esta gran casa.
    </code></p>


    
    
    <p>
&Oacute;, incluso:
    </p>


    
    
    <p><code>
    <br>


/LTX
    <br>


/1 = locBiblio(biblio.mod, biblio.jpg)
    <br>


La biblioteca de esta gran casa.
    </code></p>


    
    
    <p>

La m&uacute;sica ser&aacute; reproducida al entrar en la habitaci&oacute;n <i>locBiblio</i>. N&oacute;tese
que el identificador <b>debe</b> coincidir con el nombre del fichero.


    </p>


    
    
    <p></p>


  </li>


  <li> pic = gr&aacute;fico (se pinta autom&aacute;ticamente al entrar en la localidad)
Se define en la secci&oacute;n de localidades. 
Permite referirse a un gr&aacute;fico para una localidad (un n&uacute;mero de 0 a 255) mediante
un identificador.
    
    
    <p><code>
    <br>


/LTX
    <br>


/1 = locBiblio
    <br>


#define msc biblio.mod = 1
    <br>


#define pic biblio.jpg = 1
    <br>


La biblioteca de esta gran casa.
    </code></p>


    
    
    <p>
&Oacute;, tambi&eacute;n:
    </p>


    
    
    <p><code>
    <br>


/LTX
    <br>


/1 = locBiblio(biblio.jpg)
    <br>


La biblioteca de esta gran casa.
    </code></p>


    
    
    <p>
&Oacute;, incluso:
    </p>


    
    
    <p><code>
    <br>


/LTX
    <br>


/1 = locBiblio(biblio.jpg, biblio.mod)
    <br>


La biblioteca de esta gran casa.
    </code></p>


    
    
    <p>

El gr&aacute;fico ser&aacute; pintado al entrar en la habitaci&oacute;n <i>locBiblio</i>. N&oacute;tese que
el identificador <b>debe</b> coincidir con el nombre del fichero.


    </p>


    
    
    <p></p>


  </li>


  <li> grf = gr&aacute;fico (no est&aacute; relacionado con ninguna localidad)<br>



Se define en la secci&oacute;n denominada DEF (ya que no est&aacute; asociado ni
a una localidad ni a ninguna otra entidad).
    <br>


La zona DEF es la zona situada entre el comienzo del fichero y
la l&iacute;nea <code>/CTL</code>. Es decir, el comienzo del fichero.
Permite referirse a un gr&aacute;fico (un n&uacute;mero de 0 a 2^31) mediante
un identificador.
    
    
    <p><code>
    <br>


#define grf puerta_abierta.jpg = 1
    <br>


/CTL
    </code></p>


    
    
    <p>
M&aacute;s tarde, puede reemplazarse con:
    </p>


    
    
    <p><code>
    <br>


ABRE PUERTA AT locBiblio
    <br>


&nbsp;&nbsp;PRESENT objLlave
    <br>


&nbsp;&nbsp;EQ flgPuerta_abierta_sw 1
    <br>


&nbsp;&nbsp;MESSAGE msgPuerta_abierta_desc
    <br>


&nbsp;&nbsp;PICTURE puerta_abierta.jpg
    <br>


&nbsp;&nbsp;BEEP puerta_abriendose_snd 0
    <br>


&nbsp;&nbsp;ANYKEY
    <br>


&nbsp;&nbsp;DESC
    <br>


&nbsp;&nbsp;DONE
    </code></p>


    
    
    <p>
    <b>Nota:</b> <i>el c&oacute;digo 0 se refiere siempre al gr&aacute;fico que se pinta cuando
el jugador est&aacute; a oscuras (de existir).</i>



    </p>


    
    
    <p></p>


  </li>


  <li> const = constante (no guarda relaci&oacute;n con objetos, localidades ...)<br>



Se define en la secci&oacute;n denominada DEF (ya que no est&aacute; asociado ni
a una localidad ni a ninguna otra entidad), o bien en cualquier
secci&oacute;n /PRO.
Es posible no dar ning&uacute;n valor a la constante, en cuyo caso pasa a valer cero.
    
    
    <p><code>
    <br>


#define const ALTA_RES
    <br>


/CTL
    <br>


/PRO 0
    <br>


#define const NUM_MAX_OBJETOS = 5
    </code></p>


    
    
    <p>
M&aacute;s tarde, puede reemplazarse con:
    </p>


    
    
    <p><code>
    <br>


COGE _  LT num_objetos_en_jugador NUM_MAX_OBJETOS
    <br>


	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; AUTOG
    <br>


	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; DONE
    </code></p>


    
    
    <p>




    </p>


    
    
    <p></p>


  </li>


  <li> macro = macrosustituci&oacute;n (no guarda relaci&oacute;n con objetos, localidades ...)<br>



Se define en la secci&oacute;n denominada DEF (ya que no est&aacute; asociado ni
a una localidad ni a ninguna otra entidad), o bien en cualquier
secci&oacute;n /PRO.
    
    
    <p><code>
/PRO 0
    <br>


#define macro IF_jugadorEnLlevando "AT %1"
    <br>


&nbsp;&nbsp;+ "CARRIED %2"
    </code></p>


    
    
    <p>
M&aacute;s tarde, puede reemplazarse con:
    </p>


    
    
    <p><code>
    <br>


COGE CERILLAS  IF_jugadorEnLlevando&nbsp;(locBiblio, objCerillas)
    <br>



&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&amp;n
bsp;&nbsp;&nbsp;&nbsp;&nbsp; MESSAGE msgCoges_las_cerillas_desc
    <br>


	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; AUTOG
    <br>


	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; DONE
    </code></p>


    
    
    <p>
    </p>


    
    
    <p>
Es sustituido por:
    </p>


    
    
    <p><code>
    <br>


COGE CERILLAS  AT locBiblio
    <br>


 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; CARRIED objCerillas 
    <br>



&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; MESSAGE
msgCoges_las_cerillas_desc
    <br>



&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; AUTOG
    <br>



&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
DONE
    </code></p>


    
    
    <p>
    </p>


    
    
    <p>
Y, finalmente, por (suponiendo que los identificadores han sido definidos
antes):
    </p>


    
    
    <p>
    </p>


    
    
    <p><code>
    <br>


COGE CERILLAS  AT 1 ; sust(IF_jugadorEnLlevando) ; sust(locBiblio)
    <br>


 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; CARRIED 2 ; sust(objCerillas)
    <br>



&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; MESSAGE 34 ; sust(msgCoges_las_cerillas_desc)
    <br>



&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; AUTOG
    <br>



&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
DONE
    </code></p>


    
    
    <p>
    </p>


    
    
    <p>
N&oacute;tese que cada l&iacute;nea (al margen de la primera) debe indicarse con un '+'.
Cada vez que se a&ntilde;ade una l&iacute;nea con (+ "xxxxx"), el contenido de la
macrosustituci&oacute;n se actualiza con el nuevo texto, m&aacute;s el antiguo. No se a&ntilde;ade nada m&aacute;s,
exceptuando un cambio de l&iacute;nea. Es decir, cada vez que realmente se a&ntilde;ade un
nuevo
contenido a la macro, &eacute;ste aparecer&aacute; en una nueva l&iacute;nea.
    </p>


    
    
    <p><b>NOTA: </b><i>La sintaxis indicada es necesariamente as&iacute;: el nombre de la
macro, uno o m&aacute;s espacios, par&eacute;ntesis, espacios (o no), argumento de la macro, y sin
espacios, una coma o un cierre de par&eacute;ntesis.
    </i>


    </p>


  </li>


</ul>




<p>
</p>


<h4>Realizaci&oacute;n de reemplazos</h4>



<p>
No se utiliza ninguna sintaxis especial. Como compatibilidad hacia atr&aacute;s,
se puede colocar "&amp;&amp;" antes de los identificadores, pero no es necesario.
Para reemplazar el uso habitual de n&uacute;meros, es decir:
</p>


<p>
<code>
CARRIED   7; llevas la linterna
</code>
</p>


<p>
por un uso de m&aacute;s alto nivel:
</p>


<p>
<code>
/OTX
<br>


; ...
<br>


/7 = objLinterna
<br>


Una linterna roja.
<br>


; ...
<br>


CARRIED  objLinterna ; llevas la linterna
</code>
</p>


<p>
... suponiendo que se haya <i>#definido</i> el objeto 7 como objLinterna, tal y
como se muestra en el ejemplo.
</p>


<p>
Finalmente, txtPAWS efectuar&iacute;a el reemplazo, es decir, lo traducir&iacute;a como:
</p>


<p>
<code>
/OTX
<br>


; ...
<br>


/7
<br>


Una linterna roja.
<br>


; ...
<br>


CARRIED  7 ; llevas la linterna ; sust(objLinterna)
</code>
</p>


<p>
<b>NOTA:</b> <i>Es IMPORTANTE que haya un espacio delimitando el final del
identificador,
antes del ';',  es decir, del comentario, si &eacute;ste existe.</i>
</p>


<p>
</p>


<h5>El vocabulario</h5>


Adem&aacute;s, el vocabulario del juego es parseado e incorporado al
espacio de nombres del juego. As&iacute;, si en el vocabulario del
juego (secci&oacute;n /VOC) hay una entrada del tipo:

<p>
<code>
/VOC
<br>


; ... m&aacute;s cosas
<br>


  cuchillo noun 2
<br>


; ... m&aacute;s cosas
</code>
</p>


<p>
... entonces el identificador <code>_voc_cuchillo</code> estar&aacute; disponible, y ser&aacute; sustitu&iacute;do, cuando se encuentre, por el valor 2.
</p>


<p>
</p>


<p>



</p>


<p>
</p>


<h2>Compilaci&oacute;n condicional</h2>



<p>Es posible, al igual que en muchos otros preprocesadores, indicar
c&oacute;digo que puede ser compilado y c&oacute;digo que no va a serlo
en ning&uacute;n caso. Un ejemplo pr&aacute;ctico podr&iacute;a ser que
quisi&eacute;ramos tener dos versiones de una misma aventura: una con
gr&aacute;ficos de alta resoluci&oacute;n y otra con gr&aacute;ficos de
baja resoluci&oacute;n. Por ejemplo, en la secci&oacute;n DEF:
</p>


<p>
<code>
<br>


#define const ALTA_RES
<br>



<br>


#ifdef ALTA_RES
<br>


&nbsp;&nbsp;#define grf intro_ar.jpg = 1
<br>


#else
<br>


&nbsp;&nbsp;#define grf intro_br.jpg = 1
<br>


#endif
<br>


/CTL
<br>


; ... m&aacute;s cosas
</code>
</p>


<p>N&oacute;tese que este ejemplo hace uso de una nueva
caracter&iacute;stica que consiste en permitir la definici&oacute;n de
constantes sin asignarles valor, pasando a valer cero.
Es posible comentar la l&iacute;nea que define ALTA_RES, y de esta
forma se elegir&aacute; el fichero intro_br.jog, en lugar de
intro_ar.jpg
</p>


<p>
N&oacute;tese que #ifdef, tiene su correspondencia complementaria en #ifndef, que
hace que se compilen las instrucciones si un identificador NO est&aacute; definido.
</p>


<p>
El conjunto de instrucciones de preprocesador soportadas son las siguientes:
</p>


<p>
<code>
#ifdef
<br>


#ifndef
<br>


#else
<br>


#endif
</code>
</p>


<p>




</p>


<h2>Historial de cambios y agradecimientos</h2>



<p>
Debo agradecer, especialmente, a dos personas, el desarrollo de
txtPAWS. <u>Yokiyoki</u> acogi&oacute; con alegr&iacute;a este proyecto, me anim&oacute; a mejorarlo
y lo incluy&oacute; r&aacute;pidamente entre los "complementos oficiales" de Paguagl&uacute;s. Me sugiri&oacute;
mejoras, y lo teste&oacute; en varias ocasiones con muy interesantes comentarios.
Tambi&eacute;n <u>Uto</u>, que hizo lo mismo que Yokiyoki, pero con Supergl&uacute;s en esta
ocasi&oacute;n, incluy&eacute;ndolo entusi&aacute;sticamente "de serie" en el paquete, como "complemento
oficial", por considerarlo "muy &uacute;til". Adem&aacute;s, <u>Uto</u> es hoy por hoy casi el
<u>betatester</u> oficial, sugiriendo mejoras y encontrando bugs (cada vez
menos, afortunadamente) a resolver.
</p>


<p>Gracias tambi&eacute;n a todos aquellos que desarroll&aacute;is con <i>txtPAWS</i> como
preprocesador, y que por tanto est&aacute;is de acuerdo en
no utilizar <i>l&aacute;piz y papel</i> para vuestras aventuras. Este peque&ntilde;o programa est&aacute; dedicado a vosotros.
</p>


<p>
<table style="width: 100%;" border="1" cellpadding="5" cellspacing="5">



  <tbody>


    <tr>



      <td style="width: 33%;">Versi&oacute;n 0.1</td>



      <td>Permite sustituciones de localidades, mensajes, objetos y banderas.
      </td>



    </tr>


    <tr>



      <td width="33%">Versi&oacute;n 0.5</td>



      <td>A&ntilde;ade las posibilidad de sustituir gr&aacute;ficos y m&uacute;sica.
                           Los identificadores son ("msc","pic", "grf", "snd")), correspondientes
                           con gr&aacute;ficos y m&uacute;sica por habitaci&oacute;n, gr&aacute;ficos "libres" y efectos
                           sonoros "libres".
                           Genera el fichero de recursos autom&aacute;ticamente.
      </td>



    </tr>


    <tr>



      <td>Versi&oacute;n 0.6</td>



      <td>A&ntilde;ade las posibilidad de definir constantes con "const" como clave.
                           Permite definir objetos en /OTX.
      </td>



    </tr>


    <tr>



      <td>Versi&oacute;n 0.7</td>



      <td>Corrige varios bugs, introduciendo otro.
      </td>



    </tr>


    <tr>



      <td>Versi&oacute;n 0.71</td>



      <td>Corrige un bug introducido en una versi&oacute;n anterior: al eliminar
los espacios en blanco antes de cada l&iacute;nea, que hac&iacute;a que las tablas de
procesos fueran incompilables, ya que cada entrada debe empezar en la
primera columna, y no volver a esa columna hasta la siguiente entrada.
      </td>



    </tr>


    <tr>



      <td>Versi&oacute;n 0.75</td>



      <td>Introduce la posibilidad de definir constantes de texto, no s&oacute;lo num&eacute;ricas,
con nombre "macro". El nombre es debido a que la siguiente versi&oacute;n estable, la
0.8 contendr&aacute; macros similares al del preprocesador de C.
      </td>



    </tr>


    <tr>



      <td>Versi&oacute;n 0.76</td>



      <td>Corrige un peque&ntilde;o bug que se produc&iacute;a al
descartar el resto de la l&iacute;nea cuando &eacute;sta
conten&iacute;a un /21, /CTL, ... es decir, un cambio de estado.
Afectaba sobre todo a los objetos, que suelen definirse cada uno de
ellos en una sola l&iacute;nea, y que no obten&iacute;an sus
sustituciones realizadas.
      </td>



    </tr>


    <tr>



      <td>Versi&oacute;n 0.8</td>



      <td>Correcci&oacute;n de varios bugs peque&ntilde;os no
detectados desde la inclusi&oacute;n de la posibilidad de
macrosustituciones, en la versi&oacute;n 0.75. El c&oacute;digo ahora
ha sido revisado para que no sea posible que el preprocesador aborte
debido a un error
de sobreescritura en memoria, posibilidad que no hab&iacute;a sucedido
hasta ahora, pero ...
      <br>


Como adiciones: 
      
      
      <ol>



        
        
        <p></p>


        <li>se mejoran los mensajes de error
          
          
          <p></p>


        </li>


        <li>se a&ntilde;ade la posibilidad de que una macro ocupe varias l&iacute;neas
          
          
          <p></p>


        </li>


        <li>se a&ntilde;aden los par&aacute;metros a las macros
          
          
          <p></p>


        </li>


        <li>ya no es necesario colocar "&amp;&amp;" antes de los identificadores
        </li>


      
      
      </ol>



      </td>



    </tr>



    <tr>


      <td>Versi&oacute;n 0.85</td>



      <td>Correcci&oacute;n de varios bugs.
      </td>



    </tr>



    <tr>



      <td>Versi&oacute;n 0.9</td>



      <td>Varios cambios, de ellos el m&aacute;s importante es que ahora
es posible reemplazar identificadores pegados a una barra, y
el reemplazo se hace antes de considerar ninguna estructura de control,
por lo que es mucho m&aacute;s &uacute;til.
      <br>


Como adiciones: 
      
      
      <ol>



        
        
        <p></p>


        <li>se puede poner #define y ##define, ##include e #include
          
          
          <p></p>


        </li>


        <li>define, include y el resto de palabras clave ya no son sensibles al contexto
          
          
          <p></p>


        </li>


        <li>arreglado alg&uacute;n bug (sustituir con '@' pegado, por ejemplo)
          
          
          <p></p>


        </li>


        <li>es posible definir mensaje, identificadores ... etc, cuando se definen
en PAWS, /1 = casa, por ejemplo.
          
          
          <p></p>


        </li>


        <li>Se completa la documentaci&oacute;n.
        </li>


      
      
      </ol>


      </td>


    </tr>



    <tr>



      <td>Versi&oacute;n 0.91</td>



      <td>Se a&ntilde;ade la posibilidad de definir gr&aacute;ficos y sonido de manera directa.
Se corrige alg&uacute;n peque&ntilde;o bug. Se a&ntilde;ade el soporte de empleo de txtPAWS para Inform.
      </td>



    </tr>



    <tr>



      <td>Versi&oacute;n 0.92</td>



      <td>El vocabulario es parseado autom&aacute;ticamente e
introducido en uno de los espacios de nombres. Por ejemplo, si cuchillo
es definido como "nombre", es decir, "cuchillo noun 2", entonces
estar&aacute; disponible el identificador _voc_cuchillo con el valor 2.
      </td>



    </tr>



    <tr>



      <td>Versi&oacute;n 1.00</td>



      <td>Comprueba que, para gr&aacute;ficos y sonidos, no haya
m&aacute;s de un item con el mismo identificador. A&ntilde;ade
compilaci&oacute;n condicional con #ifdef/#ifndef, #else y #endif.
Permite definir directorios donde buscar los ficheros de recursos, y
especificar, PATH inclu&iacute;do, el directorio final. A&ntilde;ade
soporte para caracteres especiales en identificadores.
      </td>



    </tr>


    <tr>


      <td>Versi&oacute;n 1.2</td>


      <td>Se a&ntilde;ade un soporte para internacionalizaci&oacute;n,
por ahora con espa&ntilde;ol e ingl&eacute;s, pero dej&aacute;ndolo
abierto, de manera que se pueda f&aacute;cilmente, modificando msg.h y
msg.cpp, a&ntilde;adir nuevas traducciones.<br>


Nuevos formatos para ficheros de recursos: a&ntilde;adido el soporte
para SVG, MP3, OGM y OGG. Adem&aacute;s, ahora los errores con los
ficheros de recursos (que no se encuentren o que no se correspondan con
un tipo soportado), han ascendido de categor&iacute;a hasta generarse
un error de compilaci&oacute;n.</td>


    </tr>
    <tr>
      <td align="undefined" valign="undefined">Versi&oacute;n 1.21</td>
      <td align="undefined" valign="undefined">Correcci&oacute;n de
errores: debido a un peque&ntilde;o error, la inclusi&oacute;n de los
archivos en el controlador no funcionaba si la extensi&oacute;n no iba
en may&uacute;sculas. En el blc, el nombre del archivo ULX se generaba
incorrectamente, ya que faltaba un punto entre el nombre y la
extensi&oacute;n. El nombre de recurso para OGG ha cambiado respecto a
las previsiones iniciales, y ahora es OGGV, aspecto contemplado ahora.</td>
    </tr><tr><td style="text-align: left;" valign="middle">Versi&oacute;n 1.22</td><td style="text-align: justify;" valign="middle">Correcci&oacute;n
de errores: un peque&ntilde;o error hac&iacute;a que el programa se
colgase si se hac&iacute;a una definici&oacute;n en la secci&oacute;n
de mensajes del sistema. No se permiten (se ignoran) sustituciones en
el vocabulario.<br>Nuevas caracter&iacute;sticas: tras la
traducci&oacute;n, txtPAWS hace un chequeo sem&aacute;ntico sobre los
identificados empleados por el usuario, de manera que no puedan
coincidir con un condacto o una palabra de vocabulario.</td></tr>








  
  
  </tbody>
</table>







</p>


<p>
</p>


<h2>Licencias y otras yerbas</h2>



<h3>Licencia</h3>



Este programa se entrega tal cu&aacute;l est&aacute;. No se admitir&aacute; ning&uacute;n tipo de reclamaci&oacute;n
respecto al funcionamiento del mismo, incluyendo especialmente cualquier da&ntilde;o,
f&iacute;sico, moral o material que pudiera derivarse.
Este programa es <i>GPL</i>.
&Eacute;sto quiere decir que puede ser copiado,
utilizado, e incluso, modificado, libremente, si bien se
agradecer&aacute; el contactar con el autor para
que autorice una modificaci&oacute;n (y que, de ser &uacute;til,
probablemente prefiera hacerla &eacute;l mismo, o, en su caso, incorporarla al proyecto). En caso de no recibir
autorizaci&oacute;n, o de no poder
contactar con el autor, se agradecer&iacute;a en gran medida cambiar el
nombre del programa,
e indicar expresamente, en cualquier caso, que se ha utilizado como
base
el c&oacute;digo fuente de <i>txtPAWS</i>, de Baltasar, 
con e.mail <i>baltasarq@yahoo.es</i>
y p&aacute;gina web <i>http://caad.mine.nu/baltasarq/</i>,
en un lugar visible de la documentaci&oacute;n.
<br>


La principal restricci&oacute;n de la <a href="http://www.gnu.org/licenses/gpl.txt">licencia GPL</a> es que "cualquier cosa" que se haga con este c&oacute;digo deber&aacute; seguir siendo GPL.
<h3>Bugs y dudas</h3>



Ante cualquier error, consultar la l&iacute;nea en el fichero <i>.txp, .txi, .txp.log
y txi.log</i>. El programa genera dos ficheros, el <i>.txi</i> donde est&aacute;n todos los
ficheros <i>txp</i> ya incluidos, y el <i>sce</i>, cuando ya se han hecho todas las sustituciones.
Adem&aacute;s, genera otros logs, que describen todos los procesos que realiza.
<p>
Si el error sigue sin explicaci&oacute;n, consultar el <i>SCE</i> y el log del <i>TXI</i>: ah&iacute; se han anotado
todas las sustituciones e inclusiones realizadas.
</p>


<p>
Para cualquier duda o bug encontrado:<br>



        <a href="mailto:baltasarq@yahoo.es">Baltasar</a>

</p>


<h2>Comentarios t&eacute;cnicos</h2>



<p>
</p>


<h3>Compilaci&oacute;n</h3>



<p>
Para compilar este programa en Linux (o en Windows, con mingw):
</p>


<p>
<code>
$ g++ txtpaws.cpp persistente.cpp msg.cpp stringman.cpp -otxtpaws
</code>
</p>


<p>Alternativamente,</p><pre>$ make</pre><p>
Para compilar este programa en Windows, con Borland C++ Builder:
</p>


<p>
<code>
c:\&gt; bcc32 txtpaws.cpp persistente.cpp msg.cpp stringman.cpp
</code>
</p><h3>Integraci&oacute;n con otros programas</h3>



<p>
Este preprocesador puede integrarse (est&aacute; especialmente pensado para ello) en cualquier otra
herramienta. Al final del fichero "txtpaws.cpp" se encuentra el c&oacute;digo que permite
que txtpaws sea una herramienta de consola. De querer integrarlo,
probablemente en una herramienta gr&aacute;fica, basta estudiar esta
parte del c&oacute;digo para saber c&oacute;mo invocar a los objetos que realizan el proceso.
Tambi&eacute;n ser&aacute; necesario comentar la l&iacute;nea, al principio de txtpaws.cpp:
</p>


<p>
<code>
#define __TEXT__UI	// Ejecuci&oacute;n en l&iacute;nea de comando
</code>
</p>


<p>
Concretamente, existen dos funciones a proporcionar (al margen del 
<code>main()</code>, el punto de entrada):
</p>


<ul>



  
  
  <p></p>


  <li><code>void porPantalla(const string &amp;s);</code>
    
    
    <ul>


      <i>
      </i>
      
      
      <p></p>


      <li><i>Permite mostrar un mensaje, normalmente de error, por pantalla.
En caso de ser integrada en otra herramienta, la otra herramienta deber&aacute;
proporcionar esta funci&oacute;n.
        </i></li>


    
    
    </ul>



    
    
    <p></p>


  </li>


  <li><code>void muestraProceso(Scanner *, Parser *);</code>
    
    
    <ul>


      <i>
      </i>
      
      
      <p></p>


      <li><i>Permite mostrar un mensaje, o realizar cualquier otra acci&oacute;n,
cada vez que el parser procesa una l&iacute;nea del fichero del entrada.
En caso de ser integrada en otra herramienta, la otra herramienta deber&aacute;
proporcionar esta funci&oacute;n. La funci&oacute;n recibe el scanner actual y el parser
actual. N&oacute;tese que primero se ejecuta un parser para procesar los includes,
y a continuaci&oacute;n otro para procesar las definiciones y sustituciones.
        </i></li>


    
    
    </ul>



  </li>


</ul>



<p>
El siguiente conjunto de funciones puede ser de utilidad:
</p>


<ul>



  
  
  <p></p>


  <li><code>int  procesarAventura(int argc, char *argv[]);</code>
    
    
    <ul>


      <i>
      </i>
      
      
      <p></p>


      <li><i>Procesa totalmente un fichero *.txp, y todos aquellos ficheros
*.txp que se incluyan desde el mismo. Genera el fichero *.sce de resultado.
S&oacute;lo es necesario pasarle un "2" como primer argumento, y un vector de 
cadenas en el que la segunda es la aventura a procesar. El funcionamiento,
de hecho, es el mismo que en l&iacute;nea de comando. Devuelve -1 si ha ocurrido alg&uacute;n
error, 0 en otro caso.
        </i></li>


    
    
    </ul>



    
    
    <p></p>


  </li>


  <li><code>void procError(const Error &amp;e, Scanner *sce, Parser *p);</code>
    
    
    <ul>


      <i>
      </i>
      
      
      <p></p>


      <li><i>Produce, a partir de la informaci&oacute;n pasada, un mensaje de error
completo llamando a la
funci&oacute;n <code>porPantalla()</code>. Tambi&eacute;n escribe ese mensaje de error
en el fichero de log.
N&oacute;tese que txtPAWS funciona mediante excepciones para detectar las condiciones
de error, por lo que, a no ser que se use procesarAventura(), ser&aacute; necesario
a&ntilde;adir al c&oacute;digo una estructura <code>try...catch(const Error &amp;e)</code>. 
En caso de que se produzca alg&uacute;n error, puede llamarse (<code>dentro de catch()</code>) 
a est&aacute; funci&oacute;n para que genere el mensaje adecuado.
        <br>


Aunque no se aconseja (porque se pierde mucha
informaci&oacute;n, como la l&iacute;nea en la que se produjo el error),
es posible que tanto sce como p sean NULL.
        </i></li>


    
    
    </ul>




  </li>


</ul>

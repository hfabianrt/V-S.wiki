## Documentación de variables y modelado

### Documentación de variables

Para este informe recibimos una base de datos que contenía información de los sueldos que tienen profesionales en diferentes disciplinas. La base de datos fue tomada de Askamanager.org. Esta base contaba con un total de 18 variables y 27756 observaciones. A su vez, se decidió trabajar principalmente con 4 variables: **Country**, **City**, **AnnualSalary** y **Othermonetarycomp**.
Si bien en el documento de excel pareciera que AnnualSalary y Othermonetarycomp fueran variables numéricas, al cargar la base de datos se encontró que todas las variables eran string, que Country, City y AnnualSalary contaban con 93 missing values y Othermonetarycomp con 7251, por su parte.
Se procede entonces a describir cada una de las variables:
1. Timestamp: Corresponde a la fecha y hora del registro, es una variable de tipo numérica.
2. How old are you: Corresponde al rango de edad del individuo, es una variable tipo string.
3. Industry: Corresponde a la industria en la que se desempeña el individuo, es una variable tipo string. 
4. Jobtitle: Corresponde al cargo en el que se desempeña el individuo, es una variable tipo string.
5. Additionalcontextonjobtitle: Aloja información extra respecto al cargo en el que se desempeña el individuo, es una variable tipo string.
6. Annualsalary: Corresponde al salario anual del individuo. Es una variable tipo string, pero al ser convertida en una variable numérica nos arroja una media de 143437,9 para una muestra de 27663 observaciones. 
7. Othermonetarycomp: Corresponde a otras compensaciones que recibe el individuo. Es una variable tipo string, pero al ser convertida en una variable numérica nos arroja una media de 18301,2 para una muestra de 20505 observaciones. 
8. Currency: Aloja información respecto a la divisa con la cual se le paga al individuo. Contiene las principales divisas. Es una variable tipo string.
9. Currencyother: Aloja información respecto a la divisa con la cual se le paga al individuo cuando no se le paga en una de las divisas principales, es una variable tipo string.
10. Additionalcontextonincome: Aloja información extra respecto a los ingresos que percibe el individuo, es una variable tipo string.
11. Country: Corresponde al dato del país en el que el individuo trabaja,  es una variable tipo string.
12. State: Corresponde al dato del estado/departamento en el que el individuo trabaja,  es una variable tipo string.
13. City: Corresponde al dato de la ciudad en el que el individuo trabaja,  es una variable tipo string.
14. Overallyearsofprofessionalex: Corresponde al rango de años de experiencia en total del individuo,  es una variable tipo string.
15. Yearsofexperienceinfield: Corresponde al rango de años de experiencia en el campo específico en que se desempeña del individuo,  es una variable tipo string.
16. Highestlevelofeducationcompl: Corresponde al nivel máximo de educación alcanzado por el individuo,  es una variable tipo string.
17. Gender: Corresponde al género con el que el individuo se identifica,  es una variable tipo string.
18. Race: Corresponde a la raza del individuo,  es una variable tipo string.
 
### Modelado de variables

Como se mencionó anteriormente, todas las variables, excepto la variable de tiempo, venían en forma de texto (string). Se procedió a modificar las variables que incluían el salario y las compensaciones para poder trabajar con ellas, además, se crearon tres nuevas variables para realizar la conversión de las divisas a pesos colombianos: una variable para salario en COP, una para compensaciones en COP y una variable total. Se respetaron los nombres de las variables y optó por llamárseles SalannCOP, CompCOP y TotalCOP. Respecto a las variables **Country** y **City**, en miras a que había inexactitudes en los nombres de las observaciones, se crearon dos variables de prubea **lcountry** y **lcity** para realizar en ellas el modelado de los datos y mantener las variables primarias sin modificación. A continuación se explica el proceso de modelado.

#### Proceso de modelado

El proceso de limpieza de los datos se realizó a través del software STATA. En primer lugar, se generaron las variables **lcountry** y **lcity** con un comando que convierte cada una de las letras de las observaciones originales en minúscula. El proceso es el mismo para las dos variables. A continuación, se procede a modificar cualquier caracter especial (tildes, diéresis, etc) que afecte a las vocales, de manera que los nombres de los países y ciudades puedan ser homogeneizados; además, también se eliminan los espacios y las comas entre palabras. Para realizar estos cambios, en su mayoría se hizo uso del comando _for each_.

Posteriormente se genera un identificador de los nombres a partir de su inicial y las vocales y consonantes que posee la palabra. Dicha identificación se hace con el comando _soundex_. Una vez realizada la identificación la propuesta de homogeneización de las observaciones es que cada identificador único tome el nombre de la primera observación. Debido a que no hay plena seguridad de que la primera observación sea la correcta se hace un barrido por las observaciones y se modifican aquellas que posean caracteres especiales ("-", "/", "()", "remote", ".") de manera que las observaciones queden unificadas y aquellas que no corresponden, tales como missing values o errores en el diligenciamiento, no sean tenidas en cuenta al momento de armonizar el nombre contenido en la observación, teniendo en cuenta el primer valor. Para realizar estos cambios se hizo uso de los comandos replace, bysort, y split.

Ejemplo:
`gen newvar=soundex(lcity),  length(5)` \
`bysort newvar : replace lcity= lcity[1]` \
`gen lcityprueba=  strpos(lcity, "remote") > 0` \
`gen lcityprueba1=  strpos(lcity, "-") > 0` \
`gen lcityprueba2=  strpos(lcity, "(") > 0` \
`replace lcity = substr(lcity, 1, strpos(lcity, "/remote") - 1)  if strpos(lcity, "/remote")` \
`replace lcity = substr(lcity, 1, strpos(lcity, "-remote") - 1)  if strpos(lcity, "-remote")` \
`replace lcity = substr(lcity, 1, strpos(lcity, "/") - 1)  if strpos(lcity, "/")` \
`replace lcity="." if lcity=="na"` \
`replace lcity="." if lcity=="national"` \
`replace lcity="." if lcity=="n"` \
`replace lcity="." if lcity=="n/a"`

Cabe destacar que el proceso de identificación de observaciones erróneas resulta algo complejo en cuanto a que, si bien con nombres como "remote" resulta fácil identificar y modificar la observación, existen combinaciones tales como "asmallvillageinokinawaprefecture(sorry", que dificultan la identificación. Por esta razón, hay un fuerte trabajo de revisión por medio de los identificadores y las pruebas de caracteres, pero además algunos aspectos de revisión manual con el comando _sort, list y browse_

En el caso de la variable **lcountry** la única diferencia se da en la asignación de nombres según el orden. ¿Qué quiere decir esto? Bien, hay nombres como **"usa"** que poseen muchas formas de llamarlo, es decir, puede ser llamado "United States of America", "The United States of America", etc. Esto representa un problema en cuanto a que el identificador siempre tiene en cuenta la primera letra de la palabra. Así que a través de un replace se hacen los ajustes para homogeneizar los nombres después de verificar con el comando _list_ las posibles diferencias.


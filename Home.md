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

Como se mencionó anteriormente, todas las variables, excepto la variable de tiempo, venían en forma de texto (string). Se procedió a convertir las variables que incluían el salario y las compensaciones a variables numéricas con el fin de poder operar con ellas, además, se crearon tres nuevas variables para realizar la conversión de las divisas a pesos colombianos (COP): una variable para salario en COP, una para compensaciones en COP y una variable total. Se respetaron los nombres de las variables y optó por llamárseles SalannCOP, CompCOP y TotalCOP. Respecto a las variables **Country** y **City**, en miras a que había inexactitudes en los nombres de las observaciones, se crearon dos variables de prueba **lcountry** y **lcity** para realizar en ellas el modelado de los datos y mantener las variables primarias sin modificación. A continuación se explica el proceso de modelado.

#### Proceso de modelado

El proceso de limpieza de los datos se realizó a través del software STATA. En primer lugar, se generaron las variables **lcountry** y **lcity** con un comando que convierte cada una de las letras de las observaciones originales en minúsculas. El proceso, en adelante guarda mucha similitud para las dos variables. A continuación, se procede a modificar cualquier caracter especial (tildes, diéresis, etc) que afecte a las vocales, de manera que los nombres de los países y ciudades puedan ser homogeneizados; además, también se eliminan los espacios y las comas entre palabras. Para realizar estos cambios, en su mayoría se hizo uso del comando _for each_.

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

Cabe destacar que el proceso de identificación de observaciones erróneas resulta algo complejo en cuanto a que, si bien con nombres como "remote" resulta fácil identificar y modificar la observación, existen combinaciones tales como "asmallvillageinokinawaprefecture(sorry", que dificultan la identificación. Por esta razón, hay un fuerte trabajo de revisión por medio de los identificadores y las pruebas de caracteres, pero además algunos aspectos de revisión manual con el comando _sort, list y browse_.

En el caso de la variable **lcountry** la única diferencia se da en la asignación de nombres según el orden. ¿Qué quiere decir esto? Bien, hay nombres como **"usa"** que poseen muchas formas de llamarlo, es decir, puede ser llamado "United States of America", "The United States of America", etc. Esto representa un problema en cuanto a que el identificador siempre tiene en cuenta la primera letra de la palabra. Así que a través de un replace se hacen los ajustes para homogeneizar los nombres después de verificar con el comando _list_ las posibles diferencias.

Finalmente, al trabajar con las variables **Annualsalary**, **Othermonetarycom**, **Currency** y **Currencyother**, se optó por verificar por medio del comando _list_ las diferentes opciones de dividas contenidas tanto principales como otras. Entonces, al listar el número de observaciones y su  afrecuencia, se pudo unificar errores de digitación tales como **"BR$"** para el caso de **"BRL"** u otros errores tales como caracteres especiales ("-", "/", "()", "."). Además, también se hizo uso del mismo identificador utilizado para países y ciudades con el fin de homogeneizar las diferentes opciones para una divisa única.

Ejemplo:
`replace Currencyother="" if inlist(Currencyother,"N/A","NA","N/a","nA", "Na")` \
`replace Currencyother="BRL" if Currencyother=="BR$"` \
`replace Currencyother="MXN" if Currencyother=="MexicanPesos" | Currencyother=="Mexicanpesos"` \
`replace Currencyother = substr(Currencyother, 1, strpos(Currencyother, "(") - 1)  if strpos(Currencyother,"(") ` \

Luego de esto, a partir de un criterio propio se decidió no tener en cuenta cualquier dato de Annualsalary que fuera menor a 1000, debido a que se presume un error de digitación que no puede ser constatado. Así, con el comando _for each_ se generó un bucle para cada valor de salario o compensación que tuviera una relación directa con el **Currency** o **Currencyother**. El resultado de este bucle se guardó como una variable numérica en las variables creadas anteriormente **SalannCOP** y **CompCOP**, que al sumarse aritméticamente general un dato para TotalCOP. Los tipos de cambio utilizados para crear el bucle se extrajeron de _es.exchangerates.org.uk_ a fecha 11 de febrero de 2022.

Código:

`foreach v of varlist SalannCOP CompCOP{`\ 
    
	> `replace `v'= `v' * 2811.17 if Currency == "AUD" | Currencyother == "AUD"`\
> 	`replace `v'= `v' * 3939.66 if Currency == "USD" | Currencyother == "USD" `\
>         `replace `v'= `v' * 5341.79 if Currency == "GBP" | Currencyother == "GBP"`\
> 	`replace `v'= `v' * 3094.36 if Currency == "CAD" | Currencyother == "CAD"`\
> 	`replace `v'= `v' * 4254.71 if Currency == "CHF" | Currencyother == "CHF"`\
> 	`replace `v'= `v' * 4471.99 if Currency == "EUR" | Currencyother == "EUR"`\
> 	`replace `v'= `v' * 505.05 if Currency == "HKD" | Currencyother == "HKD"`\
> 	`replace `v'= `v' * 34.13 if Currency == "JPY" | Currencyother == "JPY"`\
> 	`replace `v'= `v' * 421.88 if Currency == "SEK" | Currencyother == "SEK"`\
> 	`replace `v'= `v' * 258.93 if Currency == "ZAR" | Currencyother == "ZAR"`\
> 	`replace `v'= `v' * 37.10 if Currency == "Other" & Currencyother == "ARS"`\
> 	`replace `v'= `v' * 45.81 if Currency == "Other" & Currencyother == "BDT"`\
> 	`replace `v'= `v' * 749.92 if Currency == "Other" & Currencyother == "BRL"`\
> 	`replace `v'= `v' * 619.97 if Currency == "Other" & Currencyother == "CNY"`\
> 	`replace `v'= `v' * 182.03 if Currency == "Other" & Currencyother == "CZK"`\
> 	`replace `v'= `v' * 600.97 if Currency == "Other" & Currencyother == "DKK"`\
> 	`replace `v'= `v' * 593.68 if Currency == "Other" & Currencyother == "HRK"`\
> 	`replace `v'= `v' * 0.27 if Currency == "Other" & Currencyother == "IDR"`\
> 	`replace `v'= `v' * 1217.58 if Currency == "Other" & Currencyother == "ILS"`\
> 	`replace `v'= `v' * 52.08 if Currency == "Other" & Currencyother == "INR"`\
> 	`replace `v'= `v' * 3.28 if Currency == "Other" & Currencyother == "KRW"`\
> 	`replace `v'= `v' * 19.45 if Currency == "Other" & Currencyother == "LKR"`\
> 	`replace `v'= `v' * 191.78 if Currency == "Other" & Currencyother == "MXN"`\
> 	`replace `v'= `v' * 940.37 if Currency == "Other" & Currencyother == "MYR"`\
> 	`replace `v'= `v' * 444.40 if Currency == "Other" & Currencyother == "NOK"`\
> 	`replace `v'= `v' * 2620.06 if Currency == "Other" & Currencyother == "NZD"`\
> 	`replace `v'= `v' * 76.84 if Currency == "Other" & Currencyother == "PHP"`\
> 	`replace `v'= `v' * 978.31 if Currency == "Other" & Currencyother == "PLN"`\
> 	`replace `v'= `v' * 1050.10 if Currency == "Other" & Currencyother == "SAR"`\
> 	`replace `v'= `v' * 2923.96 if Currency == "Other" & Currencyother == "SGD"`\
> 	`replace `v'= `v' * 141.16 if Currency == "Other" & Currencyother == "TWD"`\
> 	`replace `v'= `v' * 120.41 if Currency == "Other" & Currencyother == "THB"`\
> 	`replace `v'= `v' * 291.39 if Currency == "Other" & Currencyother == "TRY"`\
> 	`replace `v'= `v' * 579.60 if Currency == "Other" & Currencyother == "TTD"`\
	
`}`\


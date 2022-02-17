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

Como se mencionó anteriormente, todas las variables, excepto la variable de tiempo, venían en forma de texto (string). Se procedió a modificar las variables que incluían el salario y las compensaciones para poder trabajar con ellas, además, se crearon tres nuevas variables para realizar la conversión de las divisas a pesos colombianos: una variable para salario en COP, una para compensaciones en COP y una variable total. Se respetaron los nombres de las variables y optó por llamárseles SalannCOP, CompCOP y TotalCOP. Respecto a las variables **Country** y **City**, en miras a que había inexactitudes en los nombres de las observaciones, se crearon dos variables de prubea **lcountry** y **lcity** para realizar en ellas el modelado de los datos y mantener las variables primarias sin modificación.

Variables luego de modeladas. Durante el modelado, ustedes pueden cambiar el nombre de las variables, las pueden dejar en inglés o traducirlas al español. En cualquier caso, por buena práctica, decidan qué idioma van a usar y sean consistentes con esa decisión en todas las variables: 

Tipo de variable. 

Descripción corta, máximo 1 párrafo. 

Describir paso a paso lo que una persona debería hacer para actualizar los datos y aplicar el modelado que han diseñado. Piensen esta sección como una ayuda a alguien que los va a reemplazar en el trabajo y ésta persona debe entender con precisión cómo replicar lo que diseñaron. Este paso a paso asume que la estructura de la base de datos original no cambia en nuevas versiones. Puede ser tan detallada como ustedes quieran, pero debe ser muy claro cómo crear los nuevos campos y procedimientos para limpiar. 
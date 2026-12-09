# Análisis de cesta de compra con Python

[Basket.ipynb](Basket.ipynb) muestra cómo identificar productos que suelen comprarse juntos a partir de **9 835 transacciones** de supermercado. El notebook carga el CSV de Groceries directamente. [Datos de Groceries](https://github.com/rahulsengupta/BasketAnalysis_Groceries/blob/master/groceries.csv)

## Qué hace el notebook

1. Convierte cada compra en una fila con indicadores de presencia por producto mediante `TransactionEncoder`.
2. Aplica **Apriori** para buscar combinaciones de hasta tres productos que aparezcan en al menos el 0,1 % de las compras.
3. Genera reglas de asociación con *lift* de al menos 1. Selecciona reglas con antecedentes de dos productos para construir mapas de calor, incluidos ejemplos de cerveza, hamburguesas y comida para gatos.

| Métrica | Cómo interpretarla en una regla A → B |
|---|---|
| **Soporte** | Proporción de todas las compras que incluyen A y B. |
| **Confianza** | Proporción de las compras con A que también incluyen B. |
| **Lift** | Confianza dividida por la frecuencia general de B. Un *lift* de 2 indica que B aparece el doble de lo habitual cuando la compra incluye A. |

Las reglas describen asociaciones en las compras observadas. Sirven para explorar combinaciones de productos y formular hipótesis para pruebas posteriores.

## Cómo ejecutarlo

Instala las dependencias y abre [Basket.ipynb](Basket.ipynb) en Jupyter. Ejecuta las celdas en orden con acceso a Internet para cargar el CSV. Se usa `mlxtend` 0.23.4 o posterior para que el argumento `num_itemsets` sea opcional, como espera la llamada del notebook. [Notas de versión de mlxtend](https://rasbt.github.io/mlxtend/CHANGELOG/)

```bash
python -m pip install jupyter pandas numpy "mlxtend>=0.23.4" seaborn matplotlib
```

## English summary

This notebook demonstrates market basket analysis on **9,835 grocery transactions**. It uses Apriori to find frequent itemsets, generates association rules, and visualizes selected rules as heatmaps. Open [Basket.ipynb](Basket.ipynb) in Jupyter after installing the packages above. The first cell loads the public CSV.

## Licencia

[Apache License 2.0](LICENSE).

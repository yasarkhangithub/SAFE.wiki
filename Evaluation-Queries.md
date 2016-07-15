The queries used to evaluate SAFE are shown here:

QE-1
    PREFIX sdmx-dimension: <http://purl.org/linked-data/sdmx/2009/dimension#>
    PREFIX sdmx-measure: <http://purl.org/linked-data/sdmx/2009/measure#>
    PREFIX qb: <http://purl.org/linked-data/cube#>
    PREFIX wb-property: <http://worldbank.270a.info/property/>
    PREFIX es-property: <http://eurostat.linked-statistics.org/property#>
    PREFIX es-data: <http://eurostat.linked-statistics.org/data/>
    PREFIX es-dic-unit: <http://eurostat.linked-statistics.org/dic/>
    SELECT ?year ?gdp WHERE  { {
    ?obs qb:dataSet es-data:tec00001.
    ?obs es-property:unit   es-dic-unit:MIO_EUR.
    ?obs  es-property:geo  <http://eurostat.linked-statistics.org/dic/geo#DE>.
    ?obs  sdmx-dimension:timePeriod  ?year.
    ?obs  sdmx-dimension:obsValue  ?gdp.
    } UNION {
    ?obs wb-property:indicator  <http://worldbank.270a.info/classification/indicator/NY.GDP.MKTP.CN>.
    ?obs sdmx-dimension:refArea <http://worldbank.270a.info/classification/country/DE>.
    ?obs sdmx-measure:obsValue  ?gdpMio.
    ?obs sdmx-dimension:refPeriod  ?year.
    BIND((?gdpMio/1000000) AS ?gdp)
    }
    }
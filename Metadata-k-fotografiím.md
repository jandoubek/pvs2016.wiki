# Metadata k fotografiím

## Kdy a obecně jak?

Metadata se ukládají paralelně (tj. ve stejné složce) s fotografiemi v souboru `{{name}}.json`, kde `{{name}}` je název souboru s fotografií bez přípony. Zezačátku bych asi byl pro, aby byla 1:1 korespondence mezi soubory s metadaty a fotografiemi. Soubor s metadaty je vytvořen v moment uložení fotografie a v případě potřeby provést změny se aktualizuje. Soubor s metadaty musí být validní [JSON](http://www.json.org/) soubor se strukturou popsanou níže.

## Co se ukládá?

* Unikátní identifikátor fotografie, tj. něco, čím se odliší fotografie, byť by měly třeba stejné tagy (teoreticky asi libovolný řetězec, ale museli bychom pak skutečně kontrolovat unikátnost, zezačátku bych navrhoval to natvrdo jen generovat klidně jako třeba pořadové číslo), neměl by se měnit v čase,
* (relativní) cesta k souboru s fotografií (dává naprosto jednoznačnou provázanost na fotografii, protože teoreticky se fotografie nemusí ukládat do nějakého jednoho předvídatelného formátu),
* seznam tagů fotografie (seznam řetězců s nějakým formátem, asi bychom měli v tazích zakázat whitespace apod.),
* seznam sérií a příslušných pořadových čísel fotografie, do kterých fotografie patří (dvojice řetězce ve stejném formátu jako tag a pořadového čísla v dané sérii),
* datum a (asi lokální) čas pořízení (nemusí se teoreticky shodovat s datem uložení fotografie, lze měnit a revidovat) v [ISO formátu](https://en.wikipedia.org/wiki/ISO_8601) (asi s minimální precizností na dny).

## Jak vypadá soubor s metadaty?

Nejjednodušší asi bude to vysvětlit na příkladu:

Mějme fotografii uloženou v souboru `test.jpg` s identifikátorem `test` a tagy `tag1`, `tag2` a `tag3` pořízenou 11. prosince 2016 v 9:42 [SEČ](https://cs.wikipedia.org/wiki/St%C5%99edoevropsk%C3%BD_%C4%8Das) v Praze, která je navíc členkou sérií `series1` na místě 2 a `series2` na místě 42, pak příslušný soubor `test.json` by měl vypadat takto:

    [
        {
            "id": "test",
            "path": "test.jpg",
            "tags": [
                "tag1",
                "tag2",
                "tag3"
            ],
            "series": [
                {
                    "name": "series1",
                    "index": 2
                },
                {
                    "name": "series2",
                    "index": 42
                }
            ],
            "timestamp": "2016-12-11T09:42",
        }
    ]

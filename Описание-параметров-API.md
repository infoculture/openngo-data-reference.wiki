## Описание параметров фильтрации
Публичный API портала "Открытые НКО" представляет доступ к большей части данных базы, на которой работает сайт.

http://openngopublicapi.h5.crftr.net/v1/org/ 

Доступны следующие параметры фильтрации:
* **ogrn** - по ОГРН организации. Пример: http://openngopublicapi.h5.crftr.net/v1/org/?ogrn=1157700014086
* **inn** - по ИНН организации. Пример: http://openngopublicapi.h5.crftr.net/v1/org/?inn=7702389486
* **kpp** - по КПП организации. Пример: http://openngopublicapi.h5.crftr.net/v1/org/?inn=7702389486&kpp=770201001
* **egrulStatus** - по статусу организации (варианты: Действует, Ликвидирована). Пример: [http://openngopublicapi.h5.crftr.net/v1/org/?egrulStatus=Действует](http://openngopublicapi.h5.crftr.net/v1/org/?egrulStatus=Действует)
* **minjustForm** - по форме, согласно классификации Минюста РФ. Пример: [http://openngopublicapi.h5.crftr.net/v1/org/?minjustForm=Автономная некоммерческая организация](http://openngopublicapi.h5.crftr.net/v1/org/?minjustForm=Автономная%20некоммерческая%20организация)
* **has_reports** - по наличию у организации отчетов, поданных в Минюст РФ. Пример: http://openngopublicapi.h5.crftr.net/v1/org/?has_reports=1
* **regionCode** - по коду субъекта федерации, в котором зарегистрирована организация. Пример: http://openngopublicapi.h5.crftr.net/v1/org/?regionCode=47
* **has_44fz_94fz_contracts** - по наличию контрактов 94-ФЗ или 44-ФЗ. Пример: http://openngopublicapi.h5.crftr.net/v1/org/?has_44fz_94fz_contracts=1
* **has_grants** - по наличию финансирования из президентских грантов. Пример: http://openngopublicapi.h5.crftr.net/v1/org/?has_grants=1
* **has_subsidy** - по наличию финансирования из федеральных субсидий. Пример: http://openngopublicapi.h5.crftr.net/v1/org/?has_subsidy=1

Также доступен поиск по названию организации с помощью параметра **orgName**. Пример: 
[http://openngopublicapi.h5.crftr.net/v1/org/?orgName=инфокультура](http://openngopublicapi.h5.crftr.net/v1/org/?orgName=инфокультура)

Также доступна сортировка выдачи (парметр **sort**) по возрастанию или убыванию (параметр **desc**, по умолчанию - возрастание) по следующим признакам:
* **incomeTotal** - общей сумме поступлений из госисточников. Пример с сортировкой по убыванию: http://openngopublicapi.h5.crftr.net/v1/org/?sort=incomeTotal&desc=True
* **dateOgrn** - дате присвоения ОГРН. Пример с сортировкой по возрастанию: http://openngopublicapi.h5.crftr.net/v1/org/?sort=dateOgrn

## Поля выдачи
Описание полей выдачи см. в разделе [Характеристики и расшифровки открытых данных](https://github.com/infoculture/openngo-data-reference/wiki/Характеристики-и-расшифровки-открытых-данных)


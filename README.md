# XML and XSD example with a dependent schema

This example includes one XML document and two XSD 1.0 schemas. It contains synthetic data.

1. Open the [DevKit XML Schema validator](https://devkitlab.ru/en/xml-xsd/).
2. Open `order.xml` and attach both XSD files. Choose `order.xsd` as the main schema if asked.
3. Validate. The document passes because `42` is a positive integer.
4. Remove `types.xsd` and validate again to reproduce the missing dependency.
5. Add `types.xsd` again. Replace `42` with `abc` to reproduce a type error on line 2.

`schemaLocation="types.xsd"` is relative to the directory of `order.xsd`. Keep the two files together, or update the path if the types file moves into a subfolder.

## Пример XML с двумя схемами XSD

Откройте [валидатор XML по XSD](https://devkitlab.ru/xml-xsd/), загрузите `order.xml` и обе схемы, затем запустите проверку. Уберите `types.xsd` и запустите проверку снова, чтобы увидеть ошибку зависимости. После возврата `types.xsd` измените `42` на `abc`. Валидатор укажет на строку 2.

[Разбор ошибки schemaLocation](https://devkitlab.ru/xml-xsd/schema-location/)

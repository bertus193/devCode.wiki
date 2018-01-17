# Peticiones.

Las peticiones al servidor se harán mediante JSON, por tanto, si se desea realizar una peticion JQuery habrá que indicar:
```
dataType: 'JSON',
data: jsonAPasar
```

Para ello se formará el JSON mediante:
```
JSON.parse(JSON.stringify({'valName1': valName1Value, 'valName2': valName2Value}));
```

El controlador recogerá los datos mediante:
```
$request->input('$request->input('email')')
```


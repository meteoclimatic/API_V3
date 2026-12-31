1.- Descarga el uploader y copia el archivo meteoclimatic_v3.py en el directorio /etc/weewx/bin/user (si usas un sistema de instalación de Weewx diferente a Debian, consulta el directorio correcto en la documentación de Weewx)<br>
2.- Para Weewx con<br>
    <code>sudo systemctl stop weewx</code><br>
3.- Edita el fichero de configuración. Instrucciones más abajo.<br>
4.- Arranca Weewx con<br>
    <code>sudo systemctl start weewx<br>
 


<h2>Configuración de Weewx</h2>

Editar el fichero de configuración, por lo general weewx.conf, y añade lo siguiente a [StdRESTful]

     [[MeteoclimaticV3]]
        # Esta sección está dedicada a la configuración para enviar datos a la API V3 de Meteoclima>

        # No es válida para enviar datos a APIs más antiguas.
        # Puedes consultar la documentación y la Wiki de la API V3 en https://github.com/meteoclima>
        enable = true
        station_id = "XXXXX"
        api_key = "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
        log_success = true
        log_failure = true


En la sección [Engine][[Services] debéis añadir, al final de restful_services el texto user.meteoclimatic_v3.MeteoclimaticV3 (no olvidéis poner la coma antes para separarlo de otros servicios).

Os debe quedar así.

<code>
[Engine]
    # This section specifies which services should be run and in what order.
    
    [[Services]]
        prep_services = weewx.engine.StdTimeSynch
        data_services = ,
        process_services = weewx.engine.StdConvert, weewx.engine.StdCalibrate, weewx.engine.StdQC, weewx.wxservices.StdWXCalculate
        xtype_services = weewx.wxxtypes.StdWXXTypes, weewx.wxxtypes.StdPressureCooker, weewx.wxxtypes.StdRainRater, weewx.wxxtypes.StdDelta
        archive_services = weewx.engine.StdArchive
        restful_services = weewx.restx.StdStationRegistry, weewx.restx.StdWunderground, weewx.restx.StdPWSweather, weewx.restx.StdCWOP, weewx.restx.StdWOW, weewx.restx.StdWOWBE, weewx.restx.StdAWEKAS, user.mqtt.MQTT, user.windy.Windy, user.wcloud.WeatherCloud, user.meteoclimatic_v3.MeteoclimaticV3
        report_services = weewx.engine.StdPrint, weewx.engine.StdReport
</code>

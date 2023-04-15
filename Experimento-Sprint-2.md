## Escenario de pruebas diseñado

Se muestran a continuación los escenarios de pruebas diseñados para verificar el cumplimiento de los ASR:
![image](https://user-images.githubusercontent.com/88688814/232225828-6d2e434f-3622-41c8-9174-bf49a8e13a21.png)

## Datos y resultados de las pruebas de carga 

### ASR de Desempeño

![WhatsApp Image 2023-04-14 at 10 47 13 PM](https://user-images.githubusercontent.com/88801644/232181523-e69f644f-1737-47c9-b0d6-553263391579.jpeg)
![WhatsApp Image 2023-04-14 at 10 48 15 PM](https://user-images.githubusercontent.com/88801644/232181521-4d6cac60-1541-4147-bada-22322aef0f39.jpeg)
![WhatsApp Image 2023-04-14 at 10 49 00 PM](https://user-images.githubusercontent.com/88801644/232181524-cd374a91-8490-4bbe-9245-9cf1e7d46a24.jpeg)
![WhatsApp Image 2023-04-14 at 10 51 38 PM](https://user-images.githubusercontent.com/88801644/232181636-ba736547-37aa-4ee5-bc1b-cc344f7c465c.jpeg)

### ASR de Escalabilidad 

#### Durante
![image](https://user-images.githubusercontent.com/85649102/232190332-914c900f-ec6c-41c0-b854-4a81c6c8da1d.png)
![image](https://user-images.githubusercontent.com/85649102/232190356-c1768f5b-a747-4427-bb05-218f96224010.png)
![image](https://user-images.githubusercontent.com/85649102/232190269-fe1d5155-4ac9-4e5d-b455-b204245a9f74.png)
![image](https://user-images.githubusercontent.com/85649102/232190295-cefda0fa-ac21-4b43-baaf-a46ea7469ad2.png)
![image](https://user-images.githubusercontent.com/85649102/232190319-cfbe466d-9b3e-467e-a114-b70c2dfe0c10.png)

#### Después

![WhatsApp Image 2023-04-14 at 10 56 43 PM](https://user-images.githubusercontent.com/88801644/232181818-46bc7dfb-f8d3-4b79-8577-0329accc4432.jpeg)
![WhatsApp Image 2023-04-14 at 10 57 15 PM](https://user-images.githubusercontent.com/88801644/232181821-8f47b41e-cc4d-4e07-b9c5-0eb6ecf498d0.jpeg)
![WhatsApp Image 2023-04-14 at 10 57 44 PM](https://user-images.githubusercontent.com/88801644/232181822-d1d3cfe3-2a93-4421-994a-5d798d7762f9.jpeg)
![WhatsApp Image 2023-04-14 at 10 58 42 PM](https://user-images.githubusercontent.com/88801644/232181840-fbd5722c-79cc-47ad-95f7-e1ae920aca86.jpeg)

## Análisis de los resultados de prueba 

Para el primer ASR, el de latencia, se evidencia en la gráfica dada que los 100 usuarios probados respondieron con un tiempo menor a 500 milisegundos. Es decir, se cumple que al hacer cambios en la historia clínica de un paciente (PUT request), la operación se realice en menos de un segundo. Por otro lado, para caso del segundo ASR de escalabilidad, se puede notar en la gráfica como el sistema pasa de crear 150 historias clínicas a 250. Asimismo, en el grafico circular es evidente como el 100% de las pruebas mandadas se cumplen en su totalidad. De esta forma, se evidencia el correcto cumplimiento del ASR de escalabilidad. En resumen, se cumplió con los dos ASRs planteados para el Sprint 2.

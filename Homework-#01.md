1. shp파일 다운

부산광역시의 행정구역시군구_경계 위치에 대한 .shp파일을 국가공간정보포털에서 다운받는다.

![image](https://github.com/jangjunseo0519/jang_js/assets/143991863/e427a49a-a3f3-4e73-a8e3-2b9bf23a19d1)

2. QGIS에 .shp파일 불러오기

불러온 shp의 경우 이미 좌표계가 EPSG:5179로 설정되어 있음을 알 수 있었다.

다운받은 파일을 QGIS에 불러오고 OpenStreetMap을 연다.

![image](https://github.com/jangjunseo0519/jang_js/assets/143991863/22113886-6884-483a-a572-62ab982e706c)

3. 테이블자료를 다운
 
부산 관광문화분야 업체에 대한 엑셀 파일을 다운받는다. 

![image](https://github.com/jangjunseo0519/jang_js/assets/143991863/9546e372-a696-4b45-8945-5b3f3f588739)

4. 엑셀파일을 QGIS에 불러온다.

업체명, 시군구명, 읍면동명, 번지, 행정코드, 위도, 경도 등의 27개의 필드와 510개의 객체 정보가 있음을 알 수 있다.

![image](https://github.com/jangjunseo0519/jang_js/assets/143991863/9b7fada2-24c0-480f-8a73-21f37facabf0)

5. 불러온 테이블자료와 shp파일을 조인

동일한 필드인 테이블자료의 시군구명과 SGG_NM을 조인

![image](https://github.com/jangjunseo0519/jang_js/assets/143991863/87c98977-7e6c-4d9a-8910-4886c98db55c)

기존 shp파일의 속성테이블에 해당 속성정보가 조인되었음을 알 수 있다. 하지만 경계지도와 테이블의 객체수가 차이가 있어 각각의 구역에 한개의 객체만 조인되었음을 알 수 있었다.

![image](https://github.com/jangjunseo0519/jang_js/assets/143991863/a0051a34-2d8b-44ef-9258-5b52d8350720)

6. 부산관광지도 다운

![image](https://github.com/jangjunseo0519/jang_js/assets/143991863/80f472b1-3fd3-4dc2-9197-91c31bc34d5a)

7. 부산관광지도를 지오레퍼런스에 불러오기

![image](https://github.com/jangjunseo0519/jang_js/assets/143991863/43a56322-af25-418a-8133-651a706620fa)

8. gcp 추가하기

지도캔버스에서 찾기를 통해 gcp를 10개 설정하였다.

![image](https://github.com/jangjunseo0519/jang_js/assets/143991863/b78ef978-20f4-41cc-bc96-5ed7c4b20316)

9. 지오레퍼런싱하기

지오레퍼런싱을 통해 설정한 gcp를 조정한다.

테이블을 보면 잔여픽셀이 큰것으로 보아 관광지도의 경계면이 불확실하여 설정한 gcp의 위치가 실제지도와 차이가 있음을 알 수 있다.

![image](https://github.com/jangjunseo0519/jang_js/assets/143991863/f5af006e-db51-481f-a873-052d26bebbbb)

10. 실제 지도와 얼마나 차이 나는지 비교

실제지도와 비교한 결과 조정된 gcp가 많이 차이나 실제지도의 경계면과 불일치하는 것을 알 수 있다.

![image](https://github.com/jangjunseo0519/jang_js/assets/143991863/800b466b-077a-4627-ab8a-8b47a43fb1fb)

11. 다른 gis(시군구 경계지도)와 비교

경계지도의 경우에도 실제지도처럼 경계면이 불일치하는 것을 알 수 있다.

![image](https://github.com/jangjunseo0519/jang_js/assets/143991863/2d810112-56d5-435c-bd49-cc4dccff1d9c)


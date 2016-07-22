## Adding table item

`   removeAllItems("tr_randevu_tablosu");
    var doktor = getComponent("tr_kullanici_tablosu").selectedItem;
    if(doktor != null){   
         var tumRandevular = query("from randevu where doktor_sec.eposta='" + doktor.eposta + "'");
            foreach(rand:tumRandevular){
                addTableItem("tr_randevu_tablosu", rand);
            }
}else{
   warn("Choose Doctor","Doktor Seçin");
}`  

## Ordered List

`var saatler =  query("from saat_list order by key asc");

var saatMap = new java.util.HashMap();
saatMap.put("key","value");
foreach(saat:saatler){
    saatMap.put(saat.key,saat.desc_english);
}
saatMap.remove("key");
var saatArray = [];

var result = new java.util.HashMap();
foreach(saat:saatMap.entrySet()){
    var saatData =  create("map");
    saatData.map_key = saat.getKey();
    saatData.map_value = saat.getValue();
    saatArray.add(saatData);
}`

## Setting a combobox

`var appState1 = query("from randevu_durumu_list where key='gorusuldu'")[0];`  
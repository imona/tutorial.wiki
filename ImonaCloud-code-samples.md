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


## Query

`var secret = '6LepWQMTAAAAAGszBQjPHxrdEsctmGo0miRW4vWR';
    var response = input.dogrulama;
    recaptcha = callRestService("https://www.google.com/recaptcha/api/siteverify?secret={secret}&response={response}", "GET")
    .withUrlParameter("secret", secret)
    .withUrlParameter("response", response)
    .perform();
-------------------------------------------------------
var appointmentId = [convertToDouble(input.appointmentId).longValue()];
var getAppointment = query("from randevu where id=?", appointmentId);
var appointment = getAppointment[0];
------------------------------------------------------
------------------------------------------------------
var status = new java.util.ArrayList();
status = ["gorusuldu"]; 
var appointmentStatus = query("from randevu_durumu_list where key=?", status);
-------------------------------------------------------
-------------------------------------------------------
var andWord ="and";

var hql = " from kullanici where kullanici_tipi.key='doktor' and";
if (ad != null)
    hql +=  " ad like '" + ad + "%' " + andWord;

hql = hql.substring(0, hql.lastIndexOf(andWord));
var doktorlar = query(hql);
--------------------------------------------------------------
----------------------------------------------------------------

 totalCounts = query("select randevu_durumu.key, count(*)  from randevu where hasta_sec.eposta='" + input.eposta + "' group by randevu_durumu.key");
    paket_list = query("from user_packages where hasta_sec.eposta='" + input.eposta + "'  and  DATE_FORMAT(paket_sec.duedate,'%Y-%m-%d') >= '"+formatDate("yyyy-MM-dd", today())+"' order by paket_sec.duedate desc ");`
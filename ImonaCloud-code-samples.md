## add table item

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
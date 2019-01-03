function populateThemeMarketPage(){
    var table = getComponent("tr_theme_table");
    table.clearRows();
    table.clearColumns();

    var iconColumn = createColumn("icon", "", "", "IMAGE");
    var titleColumn = createColumn("title", "Theme", "Tema", "TEXT");
    var installedGameColumn = createColumn("installedGame", "Installed Game", "Yüklü Oyun", "TEXT");
    var gameColumn = createColumn("game", "", "", "COMBOBOX");
    var previewColumn = createColumn("install", "", "", "BUTTON");
    
    table.getTable().setColumnWidth("icon",20);
    table.getTable().setColumnWidth("game",200);
    table.getTable().setColumnWidth("installedGame",150);
    table.getTable().setColumnWidth("install",80);
    
    table.addColumn(iconColumn);
    table.addColumn(titleColumn);
    table.addColumn(installedGameColumn);
    table.addColumn(gameColumn);
    table.addColumn(previewColumn);
    var itemsArr = [];
    var gameList = entityUtils().query("from game");
    foreach(game:gameList){
        var langs = [];
        langs.add(game.display_name_tr);
        langs.add(game.display_name_en);
        var gameItem = createComboBoxItem(langs, game.id);
        itemsArr.add(gameItem);
    }
    var themeList = entityUtils().query("from game_assets");
    foreach(theme: themeList){
        var iconCell = createImageCell(theme.icon);
        var nameCell = createTextCell("<span style='font-weight: bold;'>" + theme.title + "</span>");
        var installedGame = theme.select_game == null ? "-" : theme.select_game.display_name_tr;
        var installedCell = createTextCell("<span style='font-weight: bold;'>" + installedGame + "</span>");
        var comboboxCell = createComboBoxCell("Game","Oyun",itemsArr);
        var buttonPreviewCell = createButtonCell("Install", "Yükle", "themeTableAction");
        var cells = {iconCell,nameCell,installedCell,comboboxCell,buttonPreviewCell};
        var row = createRow("row" + theme.id, cells);
        table.addRow(row);
        
    }
}

Short way of creating a rich table  

getComponent("stats_table").addColumn(createColumn("key_id", "KEY", "KEY", "TEXT"));
getComponent("stats_table").addColumn(createColumn("value_id", "VALUE", "VALUE", "TEXT"));
getComponent("stats_table").addRow(createRow("row1", {createTextCell("key"),createTextCell("value")}));
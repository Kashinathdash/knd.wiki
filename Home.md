  $("#kashinath").jqGrid({

        contentType: "application/json; charset=utf-8",
        dataType: "json",
        //data: JSON.stringify(prmNames),
        type: "POST",
        mtype: "GET",
        colModel: [
                {
                    label: 'kashiI', name: 'kashi1', key: true, formatter: LinkFormater,
                    sorttype: function (cell, rowData) {
                        return rowData.UWI;
                    }
                },
                { label: 'kandl', name: 'kand' },
                { label: 'kand1k', name: 'kand1' },
                
        ],

        loadonce: true,
        viewrecords: true,
        caption: "Search Results",
        rowNum: 10,
        rowList: [10, 20, 30],
      
        //rownumWidth: 40,
        //gridview: true,
       // sortname: UWI,
      //  sortorder: "asc",
        width: "100%",
        height: "360",
       
        jsonReader: {
            root: "rows",
            page: "page",
            total: "totalpages",
            records: "totalrecords",
            cell: "cell",
            repeatitems: true
        },
        pager: "#pagerSResults",
        gridComplete: function () {
            $("tr.jqgrow:odd").css("background", "white");
            $("tr.jqgrow:even").css("background", "white");
        }

    });

  

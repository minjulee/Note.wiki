<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <link href="lib/css/normalize.8.0.1.css" rel="stylesheet" />
    <style>
        table {
            border-collapse:collapse;
            border-spacing:0;
        }

        td, th {
            border:1px solid #000;
            line-height: 25px;            
        }        

        #tblRowAdd {
            width:50%;
        }

        #tblRowAdd input[type=text] {
            width:calc(100% - 8px);
        }

        #tblRowAdd tr td:last-child {
            text-align: center;
        }

        #tblRowAdd button {
            width:30px;
        }
    </style>    
</head>
<body>
    <table id="tblRowAdd">
        <colgroup>
            <col style="width:30%; min-width:100px" />
            <col style="width:auto" />
            <col style="width:50px;" />
        </colgroup>
        <thead>
            <tr>
                <th>컬럼 A</th>
                <th>컬럼 B</th>
                <th><button type="button" id="btnAddRow">+</button></th>
            </tr>
        </thead>
        <tbody>
        </tbody>        
    </table>
    <template id="tplTr">
        <tr>
            <td><input type="hidden" name="hdnIdx" /><input type="text" /></td>
            <td><input type="text" /></td>
            <td><button type="button" class="btnDelRow">-</button></td>
        </tr>
    </template>
    <script type="text/javascript" src="lib/js/jquery.3.6.0.js"></script>
    <script>
        $(function(){
            $('#btnAddRow').click(function(){
                fncAddRow();                         
            });

            $('#tblRowAdd').on('click', '.btnDelRow', function(){
                var $that = $(this);
                var $tr = $that.closest('tr');
                var title = $tr.find('input[type=text]').eq(0).val();
                if(title === ''){
                    $that.closest('tr').remove();
                }
                else if(title !== '' && confirm(title + '을(를) 삭제하시겠습니까?')){
                    $that.closest('tr').remove(); 
                }
            });
        });

        function fncAddRow(){
            var $tbd = $('#tblRowAdd tbody');
            $tbd.append($('#tplTr').html().trim());
        }
    </script>
</body>
</html>
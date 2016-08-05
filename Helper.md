# 简单Helper和块级Helper
* 简单Helper
`Handlebars.registerHelper('formatnumber', function(num, options){
      num = num + '';
      return num.replace(/(?=(?!^)(?:\d{3})+(?:\.|$))(\d{3}(\.\d+$)?)/g,',$1');
 });`
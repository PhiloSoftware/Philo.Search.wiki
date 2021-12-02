Binding FilterSet to querystring.  
In .Net you would like to recieve the filter as querystring params. But the default model binder has limitations around the depth of objects it will parse, or just fails to bind.  
You can use this custom model binder to bind filter sets. 
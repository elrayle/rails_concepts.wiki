## request header

**Reference:**
* https://guides.rubyonrails.org/action_controller_overview.html#the-request-object  (Lists other request methods of interest.)
* https://www.bigbinary.com/blog/mime-type-resolution-in-rails
* https://stackoverflow.com/questions/6253826/how-does-rails-determine-incoming-request-format

```
>> controller.request # returns the request that is being referenced in the remaining examples
>> controller.format # determined by 
"json"

>> request.format
#<Mime::Type:0x00007f9c93ddec08 @synonyms=[], @symbol=:jsonapi, @string="application/vnd.api+json", @hash=2140994238721826617>
>> request.format.json?     # false
>> request.format.jsonapi?  # true

>> request.headers['HTTP_ACCEPT']
"application/vnd.api+json"

>> request.base_url
"http://localhost:3000"
>> request.path
"/qa/search/local/states"
>> request.query_string
"q=n&page_limit=3&page_offset=1"
>> self_url = request.base_url + request.path + '?' + request.query_string

>> request.params
{"q"=>"n", "page_limit"=>"3", "page_offset"=>"1", "controller"=>"qa/terms", "action"=>"search", "vocab"=>"local", "subauthority"=>"states"}
>> request.query_parameters
{"q"=>"n", "page_limit"=>"3", "page_offset"=>"1"}
```

The incoming Content-Type only affects the way the request is parsed. It doesn't affect the response format.

[Since Rails 5.0](https://github.com/rails/rails/commit/44ca804229cfdf7a149eed63a2f61f387f6f9fc8), the response format is determined by checking for:

1. A format parameter (e.g. /url?format=xml)
1. The HTTP Accept header (e.g. Accept: application/json)
1. The path extension (e.g. /url.html)

You can see this in the implementation of [ActionDispatch::Http::MimeNegotation#formats](https://github.com/rails/rails/blob/v6.1.4/actionpack/lib/action_dispatch/http/mime_negotiation.rb#L69). Here is an excerpt from Rails v6.1:

```
if params_readable?
  Array(Mime[parameters[:format]])
elsif use_accept_header && valid_accept_header
  accepts
elsif extension_format = format_from_path_extension
  [extension_format]
elsif xhr?
  [Mime[:js]]
else
  [Mime[:html]]
end
```



## response header

**Reference:**
*  https://guides.rubyonrails.org/action_controller_overview.html#the-response-object  (Lists other response methods of interest.)

```
>> controller.response # returns the response that is being referenced in the remaining examples

# can also be queried through the headers `response.headers["Content-Type"]`
>> response.content_type 
nil

# can also be set through the headers `response.headers["Content-Type"] = request.headers["HTTP_ACCEPT"]`
>> response.content_type = request.headers["HTTP_ACCEPT"] 
"application/vnd.api+json"

>> response.content_type
"application/vnd.api+json"

>> response.body
"<html><head><title>Hello</title></head><body><h1>Hello World</h1></body></html>"

>> response.status
200
```
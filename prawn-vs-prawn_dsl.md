If you're using 0.2.x, this is no longer an issue. Using a regular .prawn file without the 'pdf.' calls will work, and you'll still have your instance variables. If you're using a version 0.1.x then read the following.

== .prawn vs .prawn_dsl

 "If all those pdf.'s in your template are driving you crazy, and you can't be bothered
 to do a `pdf.instance_eval do` yourself, then this will do it for you. When you use this 
 extension, the entire template is run inside a `pdf.instance_eval`. Of course, when you are 
 inside this `instance_eval` you will lose all access to the view/controller instance variables. 
 To alleviate this issue somewhat, you can assign local variables using the `:locals` option 
 of the render function. Unfortunately the `:locals` option is only honored when you use also 
 use the `:template option`. So you will have to manually specify the template for now. To see 
 this in action just look at the `dsl_*` prawnto demos." - http://cracklabs.com/prawnto/use
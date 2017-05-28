Here's the code sample I used to create the screenshot in the README.

```ruby
class Greeter < Object
  attr_accessor :name
  def greet(number = 1)
    "Hello World\n" =~ /^(\w*)/
    number.times { puts "#{$1}, #{@name}" }
  end
end
g = Greeter.new
g.name = 'Jane'
g.greet(42) # Greet Jane 42 times
```

![](https://raw.githubusercontent.com/mokolabs/black-pearl-ii/master/screenshot.png)
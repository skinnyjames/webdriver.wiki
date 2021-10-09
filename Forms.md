## Form handling

### text field
```crystal
field = browser.text_field(id: "first-name")
field.set("Sean")
field.value # Sean
```

### radio
```crystal
radio = browser.radio(id: "radio")
radio.selected? # false
radio.select
radio.selected? # true
```

### checkbox
```crystal
checkbox = browser.checkbox
checkbox.checked? # false
checkbox.check
checkbox.checked? # true
```
### select list

```crystal
select_list = browser.select_list(id: "states")
select_list.select(/^United States/)
select_list.value # United States of America

# or 

option = select_list.options.find do |option|
  option.value == "US"
end

select_list.select(option)
```
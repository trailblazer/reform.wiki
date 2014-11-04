Note that this does not work if the date could be nil. If the date is nil, then the date_of_birth form will be nil too, and the :day, :month, :year properties won't even be read.

```ruby
require 'date'

class Person
  attr_accessor :date_of_birth
end

require 'reform'

class PersonForm < Reform::Form

  property :date_of_birth, virtual: true do
    property :day
    property :month
    property :year
  end

  validate :validate_date_of_birth

  def validate_date_of_birth
    unless valid_date_of_birth?
      errors.add(:date_of_birth, "Invalid date of birth")
    end
  end

  def sync
    result = super
    model.date_of_birth = parse_date_of_birth
    result
  end

  private

  def valid_date_of_birth?
    begin
      parse_date_of_birth
      true
    rescue ArgumentError => e
      false
    end
  end

  def parse_date_of_birth
    Date.new(date_of_birth.year.to_i, date_of_birth.month.to_i, date_of_birth.day.to_i)
  end

end
```

### Example of passing validation
```ruby
person = Person.new
person.date_of_birth = Date.new(2014, 2, 1)
person_form = PersonForm.new(person)

puts "Initial day in form #{person_form.date_of_birth.day}"
# => 1
puts "Initial day in model #{person.date_of_birth.day}"
# => 1

valid_form_data = {'date_of_birth' => {'year' => '2015', 'month' => '6', 'day' => '5'}}

person_form.validate(valid_form_data)
# => true
puts "Syncing!"

person_form.sync

puts "Final day in form #{person_form.date_of_birth.day}"
# => 5

puts "Final day in model #{person.date_of_birth.day}"
# => 5

puts "Final date in model #{person.date_of_birth}"
# => 2015-06-05
```

# Example of failing validation
```ruby
person = Person.new
person.date_of_birth = Date.new(2014, 2, 1)
person_form = PersonForm.new(person)

invalid_form_data = {'date_of_birth' => {'year' => '2015', 'month' => '6', 'day' => '50'}}

puts person_form.validate(invalid_form_data)
# => false

puts "Final day in form #{person_form.date_of_birth.day}"
# => 50

puts "Final day in model #{person.date_of_birth.day}"
# => 1

puts "Final date in model #{person.date_of_birth}"
# => 2014-02-01
```

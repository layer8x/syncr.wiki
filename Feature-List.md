# Listener
[Listen](https://github.com/guard/listen) adapter

### DSL usage:
```ruby
listen '/path/to/directory', to: '/other/directory/', two_way_sync: true

# command aliasing (:to and :copy_to are the same)
listen '/path/to/directory', copy_to: 'rsync://some-server:/other/directory/'

# callback example
listen '/path/to/directory' do 
  rsync directory, to: 'ssh://some-server:/other/directory/'
  puts "callback example"
end
```

# When
[Whenever](https://github.com/javan/whenever) adapter

### DSL usage:
```ruby
every :sunday, at: '12pm', copy: '/path/to/directory', to: '/other/directory/'

every 3.hours do 
  rsync directory, to: 'ssh://some-server:/other/directory/'
  puts "callback example"
end
```
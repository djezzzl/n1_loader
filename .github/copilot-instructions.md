# Copilot Instructions

Every PR must have no errors from:

```
bundle exec rubocop
bundle exec rspec spec/n1_loader_spec.rb
bundle exec rspec spec/activerecord_spec.rb
bundle exec rspec spec/ar_lazy_preload_spec.rb
bundle exec rspec spec/goldiloader_spec.rb
```

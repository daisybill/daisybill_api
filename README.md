###### ActiveRecord Style Wrapper for DaisyBill's API

## Installation

Add the following line to your application's `Gemfile`:

```ruby
gem "daisybill_api", "~> 0.1.6"
```

and run

```bash
$ bundle install
```

## Usage
For usage examples, checkout the [DaisyBill API documentation site](https://dev.daisybill.com)

You can also view the [API reference](https://www.rubydoc.info/github/daisybill/daisybill_api/master)

### Attachments
An attachment attribute accepts one of these values:

- An `IO` or `StringIO` object.
- A `String` that is an `http` or `https` URL. The gem downloads the file.
- A `String` that is the path to an existing local file. The gem opens the file.

Any other `String` raises an `ArgumentError`. The gem does not give a string to `Kernel#open`, so a string that starts with `|` does not run a shell command.

## Compatibility
This gem is tested against the following versions of Ruby:

- 2.2.3

## Contributing
1. Fork the project
2. Create a topic branch and preface with issue number if available: e.g. `4_undefined_method_name_for_nil_class`
3. Implement your change
4. Write tests!
5. Run the test suite with `bundle exec rspec spec`
6. Commit and push your changes to your fork
7. Submit a pull request. Please do not include any changes to the gemspec or version file
8. Thanks for contributing!

## License
The MIT License (MIT)

© 2015-present DaisyBill, Inc.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.

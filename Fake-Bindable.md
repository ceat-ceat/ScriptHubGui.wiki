theres no much to this one so im gonna make it quick
# Usage
you first run `loadstring(game:HttpGet("https://raw.githubusercontent.com/ceat-ceat/stuff/main/fake%20bindable"))()` to setup `_G.FakeBindable`

you then use `_G.FakeBindable.new()` to create a fake BindableEvent and from there you can use it as normal

# _**_G.FakeBindable**_
## Functions
`FakeBindable` _G.FakeBindable.new()

creates a new fake BindableEvent

# _**Fake BindableEvent**_
## Functions
### `void` Fire(`tuple` Arguments)
fires the fake BindableEvent and passes the given arguments

## Events
### `RBXScriptSignal` Event (`tuple` Arguments)
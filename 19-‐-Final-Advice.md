The safest way to use Myra successfully is:

1. pick one ASC ownership model and stick to it
2. use `Myra Ability Set` as your main runtime package
3. keep startup attribute initialization in one place
4. bind input manually by gameplay tag
5. use the attribute definition wizard when you need new native attributes
6. document your death-tag flow explicitly, because the base plugin currently separates `GameEvent.Death` and `State.Dead`

If you follow those rules, the plugin gives you a much simpler GAS workflow without forcing you to hand-build all of the usual scaffolding yourself.
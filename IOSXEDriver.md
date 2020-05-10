# Table of Contents

- [Removing Users - dealing with [confirm] prompt](#removing-users)

***

## Removing Users

In IOSXE devices, removing users causes the device to prompt for confirmation. This can be seen below in the output from manually removing a user:

```
csr1000v#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
csr1000v(config)#no username deleteme
This operation will remove all username related configurations with same name.Do you want to continue? [confirm]
```

scrapli has a method to handle exactly this type of scenario! It is the `send_interactive` method, which does what it sounds like it should do -- sends commands in an "interactive" fashion. This allows for dealing with prompts for user input or changing prompts that don't match the privilege level prompt patterns.

See the [Handling Prompts](https://github.com/carlmontanari/scrapli#handling-prompts) section of the readme for some more generic details about this method/pattern.

To handle this particular challenge we need only to understand two "interact" events, the first is sending the command that "tiggers" the prompt from the router, in this case `no username deleteme`; this input prompts the router to respond `This operation will remove all username related configurations with same name.Do you want to continue? [confirm]`. The next input we would need to enter as a user would be a newline/enter, in scrapli we can pass an empty string or a newline character. Finally, we need to understand what the router will "respond" to our newline input with... in this case the router will be back at "normal" config mode prompts.

A simple way to handle this would be to create the `interact_events` input as follows:

```python
```
# abap-messages

One message object for RAP, XCO, exceptions, logs and everything in `sy-msg*`.

## Why

ABAP has half a dozen kinds of messages, and every API wants a different one.
So the usual program is half logic and half translation:
`symsg` to `bapiret2`, `bapiret2` to `if_abap_behv_message`, `'E'` to `severity-error`.

Here:

- **One object fits everywhere.**
  `zcl_message` is a RAP message and an XCO message at the same time.
- **Types with a name.**
  `zcl_message_type_fty=>error` knows its letter, its RAP severity and its XCO type.
- **Free text without a message class.**
  And text symbols with placeholders, for texts with a translation.
- **From anything to a message.**
  Exceptions, system fields, variables and other messages all go into the same factory.

## Examples

### A message in a RAP handler

```abap
reported-Order = value #( ( %tky = order-%tky
                            %msg = new zcl_text_symbol_message( i_text_symbol = 'Only &1 pieces of &2 left'(001)
                                                                i_placeholder1 = conv #( |{ stock }| )
                                                                i_placeholder2 = conv #( order-material )
                                                                i_type = zcl_message_type_fty=>error ) ) ).
```

### An error, but not a tragedy

Any message, even an exception, becomes a new one with another type.

```abap
final(messages) = new zcl_message_fty( ).

try.

  printer->print( labels ).

catch cx_static_check into final(e).

  final(just_a_warning) = messages->clone( i_message = e
                                           i_new_type = zcl_message_type_fty=>warning ).

endtry.
```

### One type, every notation

```abap
final(type) = new zcl_message_type_fty( )->from_old( sy-msgty ).

final(for_rap) = type->rap( ).

final(for_xco) = type->xco( ).
```

### Whatever is in the system fields

```abap
final(last_words) = new zcl_message_fty( )->from_system_message( )->content( ).
```

## Dependencies

Pull this with [abapGit](https://abapgit.org) first:

1. [abap-message-component](https://github.com/whothefluff/abap-message-component)

Works in ABAP Cloud, also on steampunk (SAP BTP ABAP environment).
All public classes have a C1 release, so ABAP Cloud code in other software components can use them.

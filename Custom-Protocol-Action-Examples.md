In `invokables.py`

```
@protocol_action(name='Append Field Value to Entity', parameters=[
    ExtensionParameter(
        name='source', type_='string', label='Source Field',
        help='The ID of the protocol field to copy from'
    ),
    ExtensionParameter(
        name='target', type_='string', label='Target Field',
        help='The ID of the custom entity field to append to'
    )
])
def append_field_values(rows, context):
    """
    Appends a LIMS value to a custom entity field. Value will be copied from the
    source row to the custom field of the row's entity for each row matching the
    configured conditions for the action.
    """
    from lab7.resource.models import ResourceActionType

    util.log_protocol_action(context)

    source_id = context.action['parameters']['source']
    target_id = context.action['parameters']['target']

    msg_template = (
        'Updated {} '.format(target_id) +
        'from {} to {} via protocol action ' +
        '{} of protocol {} in sheet {} ({})'.format(
            context.action_name,
            context.protocol.name,
            context.sheet.name,
            context.sheet.uuid
        )
    )
    actions = []
    for row in rows:
        field = row.sample.get_field(target_id)
        old_value = field.value
        new_value = row.get_value(source_id)
        temp = new_value
        if old_value is None:
            old_value = ''
        if new_value is None:
            new_value = ''
        updated_value = old_value + ' ' + new_value
        field.value = updated_value
        actions.append((
            msg_template.format(old_value, temp),
            ResourceActionType.property_change(target_id, old_value, temp)
        ))
    return actions
 ```

---

```
@protocol_action(name='Decrement Inventory Item', parameters=[
    ExtensionParameter(
        name='inventory_barcode', type_='string', label='Inventory Item Barcode Field',
        help='The field ID containing the barcode of the inventory item to be decremented'
    ),
    ExtensionParameter(
        name='decrement_amount', type_='string', label='Amount to Decrement Field',
        help='The field ID of containing the amount that the inventory item should be decremented by or numeric to decrement by'
    )
])
def decrement_inventory_item(rows, context: ActionContext):
    """
    Given the item barcode and qty to decrement, reduce the inventory item qty by the specified amount.
    """
    import lab7.inventory.api as iapi
    from lab7.resource.models import ResourceActionType
    from .expressions import is_number

    util.log_protocol_action(context)

    inventory_barcode_field = context.action.get('parameters', {}).get('inventory_barcode')
    decrement_amount_field = context.action.get('parameters', {}).get('decrement_amount')
    agent = context.agent
    session = context.session

    check = util.get_config(agent, session, 'genedx', 'inventory_barcode_check')
    if check is not False:

        totalQty = {}

        for row in rows:
            decrement_amount = int(decrement_amount_field) if is_number(
                decrement_amount_field) else row.get_value(decrement_amount_field)
            inventory_barcode = row.get_value(inventory_barcode_field)
            entity_group = 'All' if context.protocol.group == 'All' else row.get_value(
                context.protocol.group) if context.protocol.group else row.sample.name
            totalQty[entity_group] = {'barcode': inventory_barcode, 'amount': decrement_amount}
        msg_template = (
            f'Decremented {inventory_barcode_field}' +
            ' ({}) by quantity {} via protocol action ' +
            '{} of protocol {} in sheet {} ({})'.format(
                context.action_name,
                context.protocol.name,
                context.sheet.name,
                context.sheet.uuid
            )
        )
        actions = []

        for decrement in totalQty.values():
            items = iapi.query_items({'barcode': decrement.get('barcode')}, session=context.session,
                                     agent=context.agent, return_dict=False)
            if not items:
                raise Exception(f'Item with barcode {decrement.get("barcode")} not found')
            item = items[0]
            item = iapi.remove_qty_from_item(
                item.uuid,
                decrement.get('amount'),
                qty_note='Protocol Action Decrement from {} of protocol {} in sheet {} ({})'.format(
                    context.action_name,
                    context.protocol.name,
                    context.sheet.name,
                    context.sheet.uuid
                ),
                session=context.session,
                agent=context.agent
            )
            actions.append((
                msg_template.format(decrement.get('barcode'), decrement.get('amount')),
                ResourceActionType.property_change('qty', item.get('initial_qty'), item.get('result_qty'))
            ))

            util.notify_from_protocol_action(
                context, 'Decremented Inventory',
                f'Decremented {inventory_barcode_field} ({decrement.get("barcode")}) by {decrement.get("amount")}')

        return actions
```
## Add To "Edit-Page"

0. available prestyled input fields: [vuematerial documentation](https://vuematerial.io/components/form)

1. Add the following snippet to the edit.vue component

```
<md-field :class="{'md-input-invalid': errors.has('fieldname')}">
  <label>{{$lang.edit.form.fieldname}} <span v-tippy :title="$lang.edit.form.fieldname_tooltip"><md-icon>help</md-icon></span></label>
    <md-textarea v-model="data.fieldname" v-validate name="fieldname" data-vv-rules="max:500" maxlength="500"></md-textarea>
    <span class="md-error">{{errors.first('fieldname')}}</span>
</md-field>
```

2. Replace 'fieldname' with the name of the field
3. Add field to dictionary in data() function in export default (edit.vue)
4. Add field to dictionary in submitData() function

## Add To "Edit in Table" 

1. Add the following snippet to the contentTableRow.vue component 
```
<td>
  <md-field :class="{'md-input-invalid': errors.has('fieldname')}">
    <md-input v-model="data.fieldname"></md-input>
    <span class="md-error">{{errors.first('fieldname')}}</span>
  </md-field>
</td>
```

2. Replace 'fieldname' with the name of the field
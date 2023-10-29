## "labbu" functions

key:<br>
{file_path} = path to the file you're loading.
{phone} = any phoneme
{phone_type} = a phoneme specification, ex: 'vowel', 'consonant', 'stop', 'affricate', etc.
{factor} = amount to do something by.

labbu is currently in development, but here is a rundown of what you can do with each function!

### ```labu = labbu.labbu()```
Initializes the module. You can give it the argument "lang" when initializing to load a custom phonetic dictionary. To do so, you'd define lang with a path to a phoneme text file, which can be written like so:
```
AP stop
SP stop
aa vowel
b stop
ch affricate
f fricative
```
You can define your phoneme with any one keyword, which can be used in other functions to check if the previous/next phoneme is a specific type, etc.

### ```labu.load_lab({file_path})```
Loads the lab into the labbu object. You can save the lab as a list instead by assigning this function to a list object.

### ```labu.load_lab_from_textgrid({file_path})```
Loads the lab from a Praat TextGrid. There's no difference from loading it this way in terms of using labbu.

### ```labu.export_lab({file_path})```
Exports the current lab to ".lab" file at the path you specify.

### ```labu.unload_lab()```
Unloads the lab, not necessary but you never know if you'll need it.

### ```labu.list_phonemes()```
Prints a list to the command line of the loaded phonetic dictionary.

### ```labu.check_label()```
Prints to the command line every index that contains a phoneme not listed in the language dictionary.

### ```labu.is_boe(i)```
Checks if the index given is the first or last in the label (mainly to prevent index errors)

### ```labu.get_length()```
Returns an int of the length of the lab file.

### ```labu.change_phone(i, {phone})```
Changes the phone at the given index "i" to any phone (does not check the dictionary... might add that.)

### ```labu.merge(i, {phone})```
Merges the label at index "i" with the next, and replaces it with "{phone}".

### ```labu.depalatilize(i)```
If the phoneme is palatal (ky, gy, ry, etc), it will split it into to ([ky] -> [k y]) and places [y] a set amount into the vowel. This was mostly to convert datasets with palatal vowels to be used in multi-singer models without palatal vowels. (Example: JPN -> ENG)
The default value is 355000, which I found to be a good middle ground after looking at labels I manually depalatilized and took an average amount.

### ```labu.get_pho_len(i)```
Returns an int of the length of a value at index "i"

### ```labu.split_label(i, {phone1}, {phone2})```
Splits a label completely in half, and changes the phoneme in the first label to {phone1} and the second to {phone2}.

### ```labu.replace_all({phone1}, {phone2})```
Replaces all instances of {phone1} in the lab with {phone2}

### ```labu.is_type({phone}, {phone_type})```
Returns true if the phoneme given is the type given. This references the default dictionary of phonemes, but has exceptions for plosives, palatal, and silence currently. If it runs into an error, it will return "False" by default to avoid any stoppages.

### ```labu.curr_phone(i)```
Returns the current label at index "i"

### ```labu.prev_phone(i)```
Returns the label before index "i" (except if "i" is the first label)

### ```labu.next_phone(i)```
Returns the label after index "i" (except if "i" is the last label)

### ```labu.clean_phones(i)```
Cleans the phoneme at index "i". This will clean the string of any numbers/tone-indicators and will turn uppercase letters to lowercase.

### ```labu.clean_all_phones()```
Cleans all phonemes in the lab.

### ```labu.normalize_time()```
Running this function ensures that there are no overlapping phonemes.

### ```labu.get_mean_phone_length({phone})```
Returns the mean length of every instance of {phone} in the lab as an int.

### ```labu.adjust_lab_end(i, {factor})```
Will adjust the end of lab "i" by amount given in {factor}. This will also ensure the start of the next label is changed, but currently does not prevent overlapping (that's on the list :sob:)

### ```labu.is_between_vowels(i)```
Checks if the phoneme at index "i" is between 2 vowels.

### ```labu.enunu2diff()```
Currently, replaces "pau" with "SP" and "br" with "AP".

### ```labu.diff2enunu()```
Does the opposite of the last one.

### ```labu.fix_spap()```
Ensures any "sp" or "ap" labels are capitalized.<br>

This is all of the currently working functions in labbu, but I'm still adding more!

# What should be done
## First connection
* uuid must be saved to server (if not already created by a previous installation)
* rid must be saved to server
* codes should be reset on server (A previous installation could exists for a given uuid)
* enable notification

## Creates 2 methods
* create_or_update(uuid, rid, enablenotification)
* reset_codes(uuid)

## Second connection
* uuid must be saved to server (if not already created by a previous installation) (issue: deleted Device object should be created on next mobile connection #18)
* rid must be saved (updated) to server
* codes should be checked, all valid local codes should be saved on server, invalid local codes has to be updated on local with 'Code invalide' comment (issue: Deleted students and mobile apps #16; )
* enable notification

## Creates 2 methods
* create_or_update(uuid, rid, enablenotification, codes = state.codes)
returns codes with
** fullname
** school (issue: Add school information on mobile code screen #19)
** code
or
** invalide message
** code

# On mobile
* Do not permit deleting a code offline (issue: Deleting student code in mobile app should be saved on the server even with not connection #17)

# Current behaviour
## First connection
1. path="/**saveregistrationid**/?rid=daNWQWT_1RY:APA91bEIDkdszN_QL1IMpegWWggmaJxwLyiyqtia3Z1At6Cnnga2eahatBce8IlXKrMZ5-9w0M6TQwJeRKTq32vKXZrw3zKWdOLc0O4mB5_Nn3-0cv0Tn9rJO2GXPRVQiwttCmgT0ddy&uuid=aa1b7e91676acae2&platform=Android"
2. path="/**resetcodeonserver**/?uuid=aa1b7e91676acae2"
3. path="/**messages**?last_update=2016-10-23%20[07:15:04]"
4. path="/**enabledevicenotifictation**/?uuid=aa1b7e91676acae2&platform=Android"

## Second connection
1. path="/**messages**?last_update=2016-10-23%20[07:15:15]"
2. path="/**resetcodeonserver**/?uuid=aa1b7e91676acae2" 
3. path="/**saveregistrationid**/?rid=daNWQWT_1RY:APA91bEIDkdszN_QL1IMpegWWggmaJxwLyiyqtia3Z1At6Cnnga2eahatBce8IlXKrMZ5-9w0M6TQwJeRKTq32vKXZrw3zKWdOLc0O4mB5_Nn3-0cv0Tn9rJO2GXPRVQiwttCmgT0ddy&uuid=aa1b7e91676acae2&platform=Android"
4. path="/**enabledevicenotifictation**/?uuid=aa1b7e91676acae2&platform=Android"
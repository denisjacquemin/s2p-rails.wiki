# What should be done
## First connection
* uuid must be saved to server
* rid must be saved to server
* codes should be reset on server (A previous installation could exists for given uuid)
* enable notification

# First connection
1. path="/**saveregistrationid**/?rid=daNWQWT_1RY:APA91bEIDkdszN_QL1IMpegWWggmaJxwLyiyqtia3Z1At6Cnnga2eahatBce8IlXKrMZ5-9w0M6TQwJeRKTq32vKXZrw3zKWdOLc0O4mB5_Nn3-0cv0Tn9rJO2GXPRVQiwttCmgT0ddy&uuid=aa1b7e91676acae2&platform=Android"
2. path="/**resetcodeonserver**/?uuid=aa1b7e91676acae2"
3. path="/**messages**?last_update=2016-10-23%20[07:15:04]"
4. path="/**enabledevicenotifictation**/?uuid=aa1b7e91676acae2&platform=Android"

# Second connection
1. path="/**messages**?last_update=2016-10-23%20[07:15:15]"
2. path="/**resetcodeonserver**/?uuid=aa1b7e91676acae2" 
3. path="/**saveregistrationid**/?rid=daNWQWT_1RY:APA91bEIDkdszN_QL1IMpegWWggmaJxwLyiyqtia3Z1At6Cnnga2eahatBce8IlXKrMZ5-9w0M6TQwJeRKTq32vKXZrw3zKWdOLc0O4mB5_Nn3-0cv0Tn9rJO2GXPRVQiwttCmgT0ddy&uuid=aa1b7e91676acae2&platform=Android"
4. path="/**enabledevicenotifictation**/?uuid=aa1b7e91676acae2&platform=Android"
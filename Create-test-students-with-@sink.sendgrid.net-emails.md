https://sendgrid.com/docs/Classroom/Troubleshooting/Delivery_Issues/safely_test_your_sending_speed.html

100.times { |i| s = Student.create(firstname: "firstname_#{i}", lastname: "lastname_#{i}", school_id: 1, code: "abcdef#{i}"); StudentEmail.create(email: "email#{i}1@sink.sendgrid.net", student_id: s.id); StudentEmail.create(email: "email#{i}2@sink.sendgrid.net", student_id: s.id);}
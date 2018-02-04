https://sendgrid.com/docs/Classroom/Troubleshooting/Delivery_Issues/safely_test_your_sending_speed.html

100.times { |i| Student.create(firstname: "firstname_#{i}", lastname: "lastname_#{i}", emails: "email#{i}1@sink.sendgrid.net email#{i}2@sink.sendgrid.net")}
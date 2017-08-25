# This page describes all tasks
## rails sync_students_followers

For each students it counts the number of devices that follow and then set the `followers` attribute on the `Student` model.

    task :sync_students_followers => :environment do
    ActiveRecord::Base.logger = Logger.new(STDOUT)
        Student.all.each do |student|
            followers_count = Device.by_codes(student.code).count
            student.update(followers: followers_count)
        end
    end
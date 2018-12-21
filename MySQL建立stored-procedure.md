
***

delimiter #

CREATE PROCEDURE testProcedure2()
BEGIN

declare i int;
set i = 0;

while i<1000 do
	INSERT INTO `o2o_log`.`kafka_log` (`kTopic`) VALUES ('test_debezium');
	set i = i+1;
end while;

END 
#
delimiter ; -- 在使用heidiSQL時這行要註解掉，原因還不知道

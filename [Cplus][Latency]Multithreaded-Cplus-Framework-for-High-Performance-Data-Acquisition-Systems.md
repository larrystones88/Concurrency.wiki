![](https://github.com/larrystones88/Concurrency/blob/master/DataAcquisition.jpg)

![](https://github.com/larrystones88/Concurrency/blob/master/FrameworkDataAcq.jpg)

# Producer Publishing Loop
# do
##     next_slot=monitor.get_next_free_slot();
##     event_pointer=monitor.get_slot_pointer(next_slot);
##     event_pointer.fill_data(data);
##     monitor.publish(next_slot);  //ring_buffer
# while(not EOF)

# Consumer Gathering Loop
# eof=false
# do
##     if(monitor->next_event(consumer_id))
##         event_ptr=monitor_gather(consumer_id);
##     else if(monitor->eof(consumer_id))
##         eof = true;
##     else
##         yield();
# while(not EOF)
# =>
# messages_latency=max(C1T-PT,C2T-PT)
Test Conclusion:
1) More Slot != Low Latency
2) C++ Boost =  Low Latency, STL is possible to achieve Low Latency
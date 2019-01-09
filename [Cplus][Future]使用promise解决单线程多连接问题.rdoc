承诺/期望
#include <future>

void process_connections(connection_set& connections)
{
     while(!done(connections))
     {
        for(connection_iterator connection=connections.begin(),end = connections.end();
            connection!=end;
            ++connection){
        if(connection->has_incoming_data())//检查是否有输入
        {
            data_packet data=connection->incoming();//
            std::promise<payload_type>& p=connection->get_promise(data.id);
            p.set_value(data.payload);
        }
        if(connection->has_outgoing_data())//检查是否有输出
        {
             outgoing_packet data=connection->top_of_outgoing_queue();
             connection->send(data.payload）;
             data.promise.set_value(true);
        }
      }
     }
}

抛出异常
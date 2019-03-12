For real time consumption of recommendations, entropy-client should consume new recommendations from pub-sub framework at topic "eu.entropy.personalized.recommendation" by connecting to default activemq port "tcp://YOUR_BROKER_IP:61616" using as context variable the end user username. 
  
Below there is an complete example of a Java subscriber Client to ENTROPY Broker : 
```
package eu.entropy.repository.broker;

import javax.jms.Connection;
import javax.jms.Destination;
import javax.jms.ExceptionListener;
import javax.jms.JMSException;
import javax.jms.Message;
import javax.jms.MessageConsumer;
import javax.jms.MessageListener;
import javax.jms.Session;
import javax.jms.TextMessage;
import org.apache.activemq.ActiveMQConnectionFactory;
import org.json.JSONObject;

/**
 *
 * @author Eleni Fotopoulou <efotopoulou@ubitech.eu>
 */
public class TestEntropyBrokerRecommendation {

    public static final String PERSONALIZED_RECOMMENDATION_ENTRY_TOPIC = "eu.entropy.personalized.recommendation";

    public static void main(String[] args) throws Exception {
        System.out.println("Java example to check Entropy broker Connectivity");
        PersonalizedRecommendationConsumer subscriber_instance = new PersonalizedRecommendationConsumer();
        subscriber_instance.run();
    }

    public static void thread(Runnable runnable, boolean daemon) {
        Thread brokerThread = new Thread(runnable);
        brokerThread.setDaemon(daemon);
        brokerThread.start();
    }

    
    public static class PersonalizedRecommendationConsumer implements Runnable, ExceptionListener {

        @Override
        public void run() {
            try {

                //Change here the username variable
                String username = "MarioSovulj1";

                System.out.println("New Connection initialization");

                // Create a ConnectionFactory
                ActiveMQConnectionFactory connectionFactory = new ActiveMQConnectionFactory("tcp://euprojects.net:61616");

                // Create a Connection
                Connection connection = connectionFactory.createConnection();
                connection.start();

                connection.setExceptionListener(this);

                // Create a Session
                Session session = connection.createSession(false, Session.AUTO_ACKNOWLEDGE);

                // Create the destination (Topic or Queue)
                Destination destination = session.createTopic(PERSONALIZED_RECOMMENDATION_ENTRY_TOPIC);

                // Create a MessageConsumer from the Session to the Topic or Queue
                MessageConsumer consumer = session.createConsumer(destination, "context = '" + username + "'");


                consumer.setMessageListener(new RecommendationListenerExample(consumer));
                connection.start();


            } catch (Exception e) {
                System.out.println("Caught: " + e);
            }
        }

        @Override
        public synchronized void onException(JMSException ex) {
            System.out.println("JMS Exception occured.  Shutting down client.");
        }
    }

    public static class RecommendationListenerExample implements MessageListener {

        MessageConsumer consumer;

        public RecommendationListenerExample(MessageConsumer mc) {
            consumer = mc;
        }

        @Override
        public void onMessage(Message msg) {
            try {
                System.out.println("New recommendation TextMessage to show to entropy end user" );

                if (msg instanceof TextMessage) {
                    TextMessage tmsg = (TextMessage) msg;
                    String recommendationJsonString = tmsg.getText();

                    JSONObject recommendation = new JSONObject(recommendationJsonString);

                    System.out.println("recommendation" + recommendation.toString());

                }

            } catch (Exception e) {
                e.printStackTrace();
            }
        }
    }

}
```

An example structure of the published  recommendations is:
```
{
	"validated": false,
	"awarded": false,
	"description": "The temperature in this room is quite low for summer time. Adjust the control valve to raise the temperature ",
        "points": 10,
        "completion_message": "Thanks for your time!",
	"id": "595bae56c0e8287b60bbb0a3",
	"recommendationTemplateName": "Temperature leve_Temperature_Increasecoolingtemperature",
	"inDateTime": "2017-07-04T15:03:49.985Z",
	"recommendationType": "Task",
	"triggeringAttributes": ["energy_net_total"],
	"activeFor": 800,
	"targetUser": "FernandoGBR2",
	"recommendationRuleName": "tempPolaris",
	"status": "SEND",
	"actionValidation": {
		"duration": 5,
		"comparisonOperator": "<",
		"targetValue": 50,
		"sensorDataStreamUri": "http://entropy.euprojects.net/BuildingSpace/iig_v2/Device/electricity/Sensor/common_electricity/Property/active_power/monitoringType/LastValueMonitoring/frequency/minute1"
	}
}
```
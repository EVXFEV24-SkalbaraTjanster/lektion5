---
author: "Lektion 5 - Microservices och Asynkron Kommunikation"
date: MMMM dd, YYYY
paging: "%d / %d"
---

# Lektion 5

God dag och välkomna!

## Agenda

1. Frågor och repetition
2. Introduktion till microservices
2. Service-to-service kommunikation
   1. Synkron vs asynkron
   2. Fördelar och nackdelar
3. Introduktion till message brokers
4. RabbitMQ
   1. Koncept och terminologi
   2. Exchange types
5. RabbitMQ med Java/Spring Boot
6. Mer om sessionhantering
7. Gruppövning
8. Eget arbete med handledning

---

# Fråga

Kolla in: <https://www.ionos.com/servers/vps>

Vad tänker och tror du det billigaste alternativet för VPS på detta väldigt bra och tillförlitliga företag? Är $2/månad too-good-to-be-true, eller räcker det med 
1 vCore CPU  -  1 GB RAM  -  10 GB NVMe
för oss att lära oss och leka med tills vi kan mer och isåfall uppgradera då?

# Svar

De har tydligen dålig reputation och bytte namn (till Ionos) på grund av det. Men om det endast är till för att leka runt kanske det inte spelar roll. Kolla även hos Azure och AWS, de har ibland gratis VPS:er.

---

# Fråga

hej, nu har jag forskat på stateles / statefula (session management) applikationer. Det vore nog lämpligt om det diskuterades i klassen: det är tre VG frågor om det och jag känner inte att det togs upp tillräckligt under lektionstid. Man kan snöa in sig ordentligt!

# Svar

Yes, enligt förfrågan pratar vi mer om det idag!

---

# Vad är microservices?

**Microservices** = arkitekturstil där systemet delas upp i små, självständiga tjänster

**Egenskaper:**
- Varje service har sitt eget ansvarsområde
- Kan deployas oberoende
- Har egen databas
- Kommunicerar via nätverk

**Kontrast: Monolith**
- Allt i en applikation
- Tight coupling
- Svår att skala specifika delar

---

# Monolith vs Microservices

```
MONOLITH                    MICROSERVICES
┌─────────────────┐        ┌───────┐ ┌───────┐
│                 │        │User   │ │Order  │
│  User           │        │Service│ │Service│
│  Order          │   →    └───┬───┘ └───┬───┘
│  Payment        │            │         │
│  Inventory      │        ┌───┴───┐ ┌───┴─────┐
│                 │        │Payment│ │Inventory│
└─────────────────┘        └───────┘ └─────────┘

- En deploy             - Oberoende deploys
- En databas            - Flera databaser
- Tight coupling        - Loose coupling
```
---

# Varför microservices?

**Fördelar:**
- Oberoende utveckling och deployment
- Olika teknologier per service
- Lättare att skala specifika delar
- Bättre felhantering (isolering)
- Mindre kodbaser att förstå

**Nackdelar:**

- Mer komplex infrastruktur
- Nätverkskommunikation
- Distribuerad data
- Svårare debugging

---

# Service-to-Service Kommunikation

**Problem:** Services behöver prata med varandra

**Exempel:**
- Order Service behöver kolla lagerstatus
- Payment Service behöver uppdatera Order
- Notification Service behöver veta om nya orders

**Två huvudsakliga sätt:**

1. **Synkron kommunikation** (request-response)
2. **Asynkron kommunikation** (message-based)

---

# Synkron Kommunikation

**REST API / HTTP**
```
Order Service          Inventory Service
     │                         │
     │──── GET /stock/123 ────▶│
     │                         │
     │◀─── 200 OK: qty=10 ─────│
     │                         │
```

**Egenskaper:**

- Väntar på svar
- Direkt kommunikation
- Tight coupling
- Enklare att förstå

**När passar det?**
- Behöver omedelbart svar
- Query operations
- Få services involverade

---

# Problem med Synkron Kommunikation

```
User Request → Order → Payment → Notification
                │         │           │
               50ms      2s         100ms
               
Total: 2150ms för användaren
```

**Problem:**

- Kedja av beroenden
- En långsam service = allt långsamt
- Om en service är nere = hela kedjan bryts
- Svårt att hantera toppar

**Exempel:**

Order Service kan ta emot 1000 orders/sekund, men Payment Service klarar bara 100/sekund → Flaskhals!

---

# Asynkron Kommunikation

**Message-based / Event-driven**
```
Order Service      Message Broker      Payment Service
     │                   │                    │
     │─────── Publish ──▶│                    │
     │   "OrderCreated"  │                    │
     │                   │                    │
     │◀── 200 OK ────────│                    │
     │                   │                    │
     │                   │◀── Subscribe ──────│
     │                   │                    │
     │                   │──────── Deliver ──▶│
```

**Egenskaper:**

- Väntar inte på svar
- Lös koppling
- Buffert vid högt tryck
- Services kan vara offline tillfälligt

---

# Fördelar med Asynkron Kommunikation

**1. Snabbare respons**
```
User Request → Order → Publish message → Response
                │           │
               50ms        5ms
               
Total: 55ms för användaren!
Payment och Notification händer i bakgrunden
```

**2. Resiliens**
- Payment Service nere? Messages köas tills den är uppe igen
- Ingen data förloras

**3. Skalbarhet**
- Flera consumers kan läsa samma messages
- Enkelt att lägga till nya services

---

# Message Broker - Vad är det?

**Message Broker** = mellanhand som tar emot, lagrar och levererar meddelanden

**Populära alternativ:**

- RabbitMQ
- Apache Kafka
- AWS SQS
- Azure Service Bus

---

# Introduktion till RabbitMQ

**RabbitMQ** = robust och populär message broker

**Historia:**

- Lanserad 2007
- Implementerar AMQP (Advanced Message Queuing Protocol)
- Skriven i Erlang
- Open source

**Varför RabbitMQ?**

- Beprövad och stabil
- Enkel att komma igång med
- Flexibel routing
- Management UI
- Bra dokumentation

---

# RabbitMQ Grundkoncept

```
Producer → Exchange → Queue → Consumer
```

**Producer (Producent)**

- Skickar meddelanden
- T.ex. Order Service

**Exchange**

- Tar emot meddelanden
- Routar till rätt köer
- Olika typer

**Queue (Kö)**

- Lagrar meddelanden
- FIFO (First In, First Out)

**Consumer (Konsument)**

- Läser och processar meddelanden
- T.ex. Payment Service

---

# Message Anatomy

**Ett meddelande består av:**

```json
{
  "properties": {
    "content_type": "application/json",
    "delivery_mode": 2,
    "correlation_id": "abc123",
    "reply_to": "response_queue"
  },
  "body": {
    "orderId": "12345",
    "amount": 599.99,
    "userId": "user789"
  }
}
```

**Viktiga properties:**

- `content_type`: Format på body
- `delivery_mode`: Persistent (2) eller inte
- `correlation_id`: För att koppla request-response
- `reply_to`: Vilket queue att svara till

---

# Exchange Types

**1. Direct Exchange**

```
Producer ──routing_key="payment"──▶ Exchange
                                        │
                  ┌─────────────────────┼─────────────┐
                  ▼                     ▼             ▼
             Queue(payment)      Queue(email)   Queue(sms)
             
Meddelande går till queue med matchande routing key
```

**Användning:** Enkel routing till specifik queue

---

# Exchange Types (fortsättning)

**2. Fanout Exchange**
```
Producer ───────────────────▶ Exchange
                                  │
            ┌─────────────────────┼─────────────┐
            ▼                     ▼             ▼
       Queue(payment)        Queue(email)   Queue(sms)
       
Meddelande går till ALLA köer
```

**Användning:** Broadcasting, events till flera services

---

# Exchange Types (fortsättning)

**3. Topic Exchange**

```
Producer ──routing_key="order.created.eu"──▶ Exchange
                                                  │
                        ┌─────────────────────────┼────────────┐
                        ▼                         ▼            ▼
                   Queue(order.*)         Queue(*.created.*)  Queue(order.#)
                   
Wildcard matching:
* = exakt ett ord
# = noll eller flera ord
```

**Användning:** Flexibel routing baserat på mönster

---

# Exchange Types (fortsättning)

**4. Headers Exchange**

```
Producer med headers: {region: "eu", type: "premium"}
                                  │
                                  ▼
                              Exchange
                                  │
            ┌─────────────────────┼─────────────┐
            ▼                     ▼             ▼
    Queue(region=eu)      Queue(type=premium)  Queue(x-match=any)
    
Routing baserat på message headers istället för routing key
```

**Användning:** Komplex routing på flera kriterier

---

# Acknowledgements (Ack)

**Problem:** Vad händer om consumer kraschar medan den processar ett meddelande?

**Lösning: Acknowledgements**
```
Queue ──────▶ Consumer
      msg1
              Processing...
              
Queue ◀────── Consumer
      ACK     Done!
      
Nu kan RabbitMQ ta bort meddelandet
```

**Typer:**
- **Auto-ack**: Meddelande tas bort direkt vid leverans
- **Manual-ack**: Consumer måste bekräfta när klar

---

# Manual Acknowledgement

```java
@RabbitListener(queues = "payment-queue")
public void processPayment(Message message, Channel channel) {
    try {
        // Process message
        String orderId = message.getBody();
        processOrder(orderId);
        
        // Acknowledge success
        channel.basicAck(message.getMessageProperties()
            .getDeliveryTag(), false);
    } catch (Exception e) {
        // Reject and requeue
        channel.basicNack(message.getMessageProperties()
            .getDeliveryTag(), false, true);
    }
}
```

**Viktigt:** Utan ACK hamnar meddelandet i "unacked" state!

---

# Dead Letter Exchange (DLX)

**Problem:** Vad händer med meddelanden som:
- Blir rejected av consumer?
- Har för många retries?
- Har expired (TTL)?

**Lösning: Dead Letter Exchange**

```
Main Queue ──failed──▶ DLX ──▶ Dead Letter Queue
                               
Här kan vi:
- Logga och analysera
- Försöka igen senare
- Skicka alert
```

---

# Message Durability

**Problem:** RabbitMQ kraschar → Alla meddelanden försvinner?

**Lösning: Persistence**

**1. Durable Queues**

```java
@Bean
Queue durableQueue() {
    return new Queue("payment-queue", true); // true = durable
}
```

**2. Persistent Messages**

```java
rabbitTemplate.convertAndSend(exchange, routingKey, message,
    msg -> {
        msg.getMessageProperties().setDeliveryMode(
            MessageDeliveryMode.PERSISTENT);
        return msg;
    });
```

---

# RabbitMQ med Spring Boot - Skapa Queue och Exchange

```java
@Configuration
public class RabbitConfig {
    
    @Bean
    Queue orderQueue() {
        return new Queue("order-queue", true);
    }
    
    @Bean
    DirectExchange orderExchange() {
        return new DirectExchange("order-exchange");
    }
    
    @Bean
    Binding binding(Queue orderQueue, DirectExchange orderExchange) {
        return BindingBuilder
            .bind(orderQueue)
            .to(orderExchange)
            .with("order.created");
    }
}
```

---

# Producer - Skicka Meddelanden

```java
@Service
public class OrderService {
    
    @Autowired
    private RabbitTemplate rabbitTemplate;
    
    public void createOrder(Order order) {
        // Save order to database
        orderRepository.save(order);
        
        // Publish message
        rabbitTemplate.convertAndSend(
            "order-exchange",
            "order.created",
            order
        );
        
        System.out.println("Order created and published!");
    }
}
```

---

# Consumer - Ta Emot Meddelanden

```java
@Component
public class PaymentListener {
    
    @RabbitListener(queues = "order-queue")
    public void processOrder(Order order) {
        System.out.println("Processing payment for: " + order.getId());
        
        // Process payment
        boolean success = paymentService.charge(
            order.getUserId(), 
            order.getAmount()
        );
        
        if (success) {
            System.out.println("Payment successful!");
        }
    }
}
```

**Det är allt!** Spring sköter:
- Connection management
- Serialization/Deserialization
- Error handling (basic)

---

# Message Converter

**Problem:** Skicka objekt, inte bara strings

**Lösning: Jackson2JsonMessageConverter**
```java
@Configuration
public class RabbitConfig {
    
    @Bean
    public MessageConverter jsonMessageConverter() {
        return new Jackson2JsonMessageConverter();
    }
    
    @Bean
    public RabbitTemplate rabbitTemplate(
            ConnectionFactory connectionFactory) {
        RabbitTemplate template = new RabbitTemplate(connectionFactory);
        template.setMessageConverter(jsonMessageConverter());
        return template;
    }
}
```

Nu kan vi skicka POJOs direkt!

---

# Session Management

1. Vad är session management?
2. Hur fungerar sessions?
3. Problem i distribuerade system
4. Fördelar och nackdelar
5. Lösningar
   1. Sticky sessions
   2. Centralized session store
6. Spring Session med Redis
7. Alternativ: JWT och OAuth2

---

# Vad är Session Management?

**Session** = temporär lagring av användardata mellan requests
**Problem:** HTTP är stateless - servern kommer inte ihåg tidigare requests

```
Request 1: Login (user: alice, password: secret123)
Request 2: View cart
Request 3: Checkout

Hur vet servern att Request 2 och 3 kommer från Alice?
Hur vet servern att Alice redan är inloggad?
```

**Lösning:** Session management!

---

# Användningsområden för Sessions

**Autentisering:**
- Hålla användare inloggade
- Spara användarroll och permissions
**E-handel:**
- Kundvagn
- Tidigare visade produkter
**Formulär:**
- Multi-step formulär
- Draft-sparning
**User Experience:**
- Språkval
- Theme preferences
- Temporary data

---

# Hur Fungerar Sessions?

```
1. User loggar in (POST /login)
   │
   ▼
2. Server skapar session
   Session ID: abc123
   Data: {userId: 42, username: "alice"}
   │
   ▼
3. Server skickar cookie till browser
   Set-Cookie: JSESSIONID=abc123
   │
   ▼
4. Browser sparar cookie
   │
   ▼
5. Nästa request (GET /profile)
   Cookie: JSESSIONID=abc123
   │
   ▼
6. Server hittar session med ID abc123
   Läser data: userId=42
   → Användaren är fortfarande inloggad!
```

---

# Sessions i Monolith

```
     Browser
        │
     Cookie: JSESSIONID=abc123
        │
        ▼
   ┌─────────────┐
   │   Server    │
   │             │
   │   Memory:   │
   │  ┌────────┐ │
   │  │ abc123 │ │ ← Session finns i server-minnet
   │  │ userId:42│ │
   │  │ cart:[...]│ │
   │  └────────┘ │
   │  ┌────────┐ │
   │  │ xyz789 │ │
   │  └────────┘ │
   └─────────────┘
```

**Enkelt och snabbt**
- Session data i server-minnet
- Direkt access

---

# Problem med Sessions i Microservices

```
     Browser
        │
     Cookie: JSESSIONID=abc123
        │
        ▼
   Load Balancer
        │
    ┌───┴───┐
    ▼       ▼
┌─────────┐ ┌─────────┐
│Server 1 │ │Server 2 │
│         │ │         │
│ abc123✓ │ │ xyz789  │ ← Session finns INTE här!
│ userId:2│ │         │
└─────────┘ └─────────┘

Request 1 → Server 1 → Session finns →  Inloggad!
Request 2 → Server 2 → Session finns INTE →  Utloggad!
```

**Problem:** Sessions delas inte mellan instanser!
**Resultat:** Användare blir slumpmässigt utloggade

---

# Session Management: Fördelar

**Enkel att använda**
- Transparent för utvecklaren
- Spring/Java EE hanterar det mesta
- Standardiserat API

**Server-side kontroll**
- Data lagras säkert på servern
- Kan invalidera sessions när som helst
- Användaren kan inte manipulera data

**Säkerhet**
- Session data exponeras inte till klienten
- Endast session ID skickas
- Svårare att hijacka än tokens

**Etablerad standard**
- Väl testad och beprövad
- Många verktyg och bibliotek
- Bred support

---

# Session Management: Nackdelar

**Skalbarhetsproblem**
- Fungerar inte direkt med flera servrar
- Behöver sticky sessions eller delad lagring
- Extra komplexitet

**Server state**
- Servern är stateful
- Svårare att skala horisontellt
- Kan inte bara starta nya instanser

**Memory footprint**
- Många sessions = mycket minne
- 100 000 användare = 100 000 sessions
- Behöver rensa gamla sessions

**Cross-domain problem**
- Cookies fungerar inte över olika domäner
- Svårt med mobila appar
- Problem med microservices på olika domäner

---

# Lösning 1: Sticky Sessions
```
     Browser (Cookie: JSESSIONID=xyz789)
        │
        ▼
   Load Balancer
   (Mappar: xyz789 → Server 2)
        │
        └────────────┐
                     ▼
┌─────────┐      ┌─────────┐
│Server 1 │      │Server 2 │
│ abc123  │      │ xyz789  │
│         │      │ userId:2│
└─────────┘      └─────────┘

Alla requests från samma session → Alltid samma server
```

**Hur det fungerar:**
- Load balancer mappar session ID till specifik server
- Alla requests från samma användare går till samma server
- Session data kan vara i server-minnet

---

# Sticky Sessions: Problem

**Problem 1: Server går ner**
```
┌─────────┐      ┌─────────┐
│Server 1 │      │Server 2 │
│ abc123  │      │         │
│ Krash   │      │         │
└─────────┘      └─────────┘

Server 1 kraschar → Alla sessions förlorade!
Alla användare måste logga in igen
```

Sticky sessions är inte idealt för produktion

---

# Lösning 2: Centralized Session Store

```
     Browser
        │
        ▼
   Load Balancer
        │
    ┌───┴───┐
    ▼       ▼
┌─────────┐ ┌─────────┐
│Server 1 │ │Server 2 │
└────┬────┘ └────┬────┘
     │           │
     └─────┬─────┘
           ▼
      ┌─────────┐
      │  Redis  │  ← Alla sessions här!
      │ abc123  │
      │ xyz789  │
      │ def456  │
      └─────────┘
```

**Fördelar:**
- Fungerar med alla servrar
- Sessions överlever server-restarts
- Load balancer kan fördela fritt

---

# Alternativ 1: Token-Based Auth (JWT)

**Stateless approach - ingen session alls!**

```
1. User loggar in
   │
   ▼
2. Server skapar JWT token
   Token: eyJhbGciOiJIUzI1NiJ9.eyJ1c2VySWQiOjQyfQ.xyz
   (Innehåller: userId, expiry, signatur)
   │
   ▼
3. Client sparar token (localStorage/cookie)
   │
   ▼
4. Varje request inkluderar token
   Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
   │
   ▼
5. Server validerar token
   - Verifierar signatur
   - Kollar expiry
   - Ingen databas lookup behövs!
```

Ingen session state på servern. Det är också mycket snabbare än sessions.

---

# JWT vs Sessions: Jämförelse

**JWT Fördelar:**
- Stateless (enklare att skala)
- Fungerar över domäner
- Ingen server-side lagring
- Perfekt för microservices
- Mindre server-belastning

**JWT Nackdelar:**

- Kan inte invalidera (måste vänta på expiry)
- Token kan bli stor (skickas varje request)
- Data exponerad (base64, inte krypterad)
- Refresh token krävs för lång session

---

# JWT vs Sessions: Jämförelse (fortsättning)

**Sessions Fördelar:**
- Kan invalidera omedelbart (logout funkar direkt)
- Data på server (säkrare)
- Mindre data skickas (bara session ID)
- Enkelt att ändra data

**Sessions Nackdelar:**

- Stateful (svårare att skala)
- Behöver delad lagring (Redis)
- Cross-domain problem
- Cookies fungerar inte alltid (mobila appar)

---

# Alternativ 2: OAuth2 / OpenID Connect

**Delegera autentisering till tredjepart**
```
User → "Login with Google" → Google Auth → Token → Your App
```

**Populära providers:**
- Google
- GitHub
- Microsoft
- Facebook
- Okta
- Auth0

**Fördelar:**

- Användare behöver inte skapa nytt konto
- Ingen password management
- Säkerhet hanteras av expert
- SSO (Single Sign-On) möjligt

---

# När används vad?

**Sessions med Redis:**
- Traditional web apps (server-side rendering)
- Behöver invalidera användare omedelbart
- Mycket session data
- Inget krav på cross-domain
- Bra kontroll över session lifecycle

**Exempel:** Admin dashboard, internal tools

---

# När används vad? (fortsättning)

**JWT:**
- REST APIs
- Mobila appar
- Microservices
- Cross-domain behov
- Stateless preferred
- Third-party API consumers

**Exempel:** Public API, SPA frontend, mobile app

**OAuth2:**
- Social login
- Third-party integration
- SSO behov
- Inte vill hantera passwords

**Exempel:** Consumer apps, B2C platforms

---

# Sammanfattning: Session Management

**Sessions:**
- Lagra användardata mellan requests
- Problem i microservices: Delas inte mellan instanser
- Lösning: Redis som centralized store
**Spring Session:**
- Transparent integration med Redis
- Samma API som vanliga sessions
- Automatisk serialisering och TTL
**Alternativ:**
- JWT: Stateless, perfekt för APIs
- OAuth2: Delegerad autentisering
**Välj baserat på:**
- Skalbarhetskrav
- Use case (web vs mobile)
- Säkerhetskrav
- Arkitektur

---

# Sammanfattning: Microservices

- **Microservices** = små, självständiga tjänster
- **Fördelar**: Oberoende deploy, skalbarhet, teknologival
- **Nackdelar**: Komplexitet, distribuerad data
- **Kommunikation**: Synkron (REST) vs Asynkron (messages)
- **Välj rätt** för rätt situation!

---

# Sammanfattning: RabbitMQ
- **Message Broker** = mellanhand för messages
- **Komponenter**: Producer, Exchange, Queue, Consumer
- **Exchange types**: Direct, Fanout, Topic, Headers
- **Acknowledgements**: Säkerställ message processing
- **DLQ**: Hantera failures gracefully

---

# Sammanfattning: Spring Boot Integration

- **Dependencies**: `spring-boot-starter-amqp`
- **Producer**: `RabbitTemplate.convertAndSend()`
- **Consumer**: `@RabbitListener`
- **Configuration**: Beans för Queue, Exchange, Binding
- **Error handling**: Manual ACK, retry, DLQ

---

# Gruppövning: Design av ett Skalbart E-handelssystem

## Syfte

Att designa och rita ett komplett skalbart system som demonstrerar förståelse för microservices-arkitektur, lastbalansering, caching, statelessness och sessionhantering.

## Scenario: "TechStore Online"

TechStore är en e-handelsplattform som säljer elektronikprodukter. Systemet måste hantera:
- 100,000+ samtidiga användare under kampanjperioder
- Produktsök och filtrering
- Användarinloggning och sessioner
- Kundvagn (shopping cart)
- Orderhantering och betalning
- Produktrekommendationer
- Orderstatusuppdateringar i realtid
- Bildgalleri för produkter

## Uppgift (90 minuter)

### Del 1: Analys (20 min)

Diskutera i gruppen:
1. Vilka microservices behövs?
2. Vilka delar är läs-intensiva vs skriv-intensiva?
3. Var behövs caching?
4. Vilka tjänster kan vara stateless?
5. Hur ska sessioner hanteras?

### Del 2: Design (50 min)
Rita ett arkitekturdiagram som inkluderar:

#### A. Klientlager
- [ ] Webb-app (SPA)
- [ ] Mobil-app
- [ ] Vilka protokoll används för kommunikation?

#### B. Gateway & Säkerhet
- [ ] API Gateway
- [ ] Autentiseringstjänst (JWT/OAuth)
- [ ] Hur hanteras användarsessioner?

#### C. Lastbalansering
- [ ] Placering av load balancer(s)
- [ ] Vilken algoritm (Round Robin, Least Connections, IP Hash)?
- [ ] Varför valde ni denna algoritm?

#### D. Microservices (minst 5 tjänster)
Föreslagna tjänster:
- **User Service**: Användarhantering, profiler
- **Product Service**: Produktkatalog, sök, filter
- **Cart Service**: Kundvagn
- **Order Service**: Orderprocessning
- **Payment Service**: Betalningshantering
- **Notification Service**: Email/SMS-notifieringar
- **Recommendation Service**: AI-baserade rekommendationer

För varje service, märk ut:
- [ ] Hur många instanser (skalbarhet)?
- [ ] Stateful eller stateless?
- [ ] Vilka databaser används?

#### E. Caching-strategi
- [ ] Redis/Memcached placering
- [ ] Vad cachas? (sessioner, produktdata, användardata?)
- [ ] Cache-aside, write-through, eller write-behind?
- [ ] TTL (Time To Live) överväganden

#### F. Databaser
- [ ] SQL vs NoSQL - var används vad?
- [ ] Read replicas för läsintensiva tjänster
- [ ] Databasreplikering
- [ ] Sharding om relevant

#### G. Asynkron Kommunikation
- [ ] Message Queue (RabbitMQ, Kafka, AWS SQS)
- [ ] Vilka processer är asynkrona?
- [ ] Event-driven arkitektur

## Redovisningskrav

Presentera för klassen (10 min per grupp):

1. **Arkitekturdiagram** - förklara dataflödet
2. **Skalbarhetsstrategi** - hur skalar ni varje komponent?
3. **Cachingstrategi** - vad, var, och varför?
4. **Sessionhantering** - centraliserad eller distribuerad?
5. **Load balancing** - algoritm och motivering
6. **Stateless design** - vilka tjänster och varför?
7. **Resiliens** - vad händer om en tjänst går ner?

## Exempel på Diskussionsfrågor

Under designfasen, överväg:

1. **Kundvagnen**: 
   - Ska den lagras i databasen, Redis, eller bara i frontend?
   - Vad händer om användaren loggar in från annan enhet?

2. **Produktsökning**: 
   - SQL LIKE-queries eller Elasticsearch?
   - Hur cachas sökresultat?

3. **Orderprocessning**: 
   - Synkron eller asynkron?
   - Vad händer om betalningen misslyckas mitt i processen?

4. **Bildhantering**: 
   - Var lagras produktbilder?
   - Hur skalas bildserving?

**Kör hårt! Kom ihåg: Det finns inget "rätt" svar, men det finns välmotiverade och dåligt motiverade val.**

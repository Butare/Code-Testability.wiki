Who is responsible for Unit Test??
    A Developer should write unit tests. not test engineeer

Four bigest untastable 
=======================
1. Location of the new Operators
2. Work in a Constructor
3. Global state
4. Law of demeter violation.


1. LOCATION OF NEW OPERATOR
---------------------

    e.g: Testing class need to know about the class to test, but
            a class to test may have the other dependecies,
            and those dependencies also have other dependecies.
        Test driver <=> Class under test -> dependecies...

    Note:
        In order to test a class you need to be able to control
        the instantiation process.

        In order to control the instantiation of an object you need
        to create seams
        a seam: is a virtual method call
        an offical definition of seam: 
            A seam is a place where you can alter behavior in your
            program without editing that place.

        A seam means you control the instantiation of a class.

    Recommendation:
        Use dependency injection frameworks (eg: Juice, spring ...)

    Examples:

    1. BAD TO TEST CODE:
    ----------------
        class House {
            Kitchen = new Kitchen();
            Bedroom bedroom;

            House() {
                bedroom = new Bedroom();
            }
        }

        // if you want to test, test would look like this:

        class HouseTest extends TestCase {
            public void testThisIsReallyHard() {
                House house = new House();

                // darn!! I'm stuck with those 
                // Kitchen and Bedroom objects created in the
                // constructor
            }
        } 

        - As you can see there's no to controll how the object 
        are binded together.

        flaw 1:
            This may be easy instantiate but if Kitchen represents
            something expensive such as file/database access it is 
            not very testable, since we could not replace the 
            Kitchen and Bedroom with a test double 

        flaw 2:
            This design is brittle, because you can never 
            polymorphically replace the behaviour of 
            Kitchen or Bedroom in the House.


    1. GOOD TO TEST CODE:

        class House {
            Kitchen kitchen;
            Bedroom bedroom;

            @Inject   // Have Guice creates objects and pass them in.
            House(Kitchen k, Bedroom b) {
                kitchen = k;
                bedroom = b;
            }
        }

        // Now, method class would look like this:

        public void testThisIsEasyandFlexible() {
            Kitchen dummyKitchen = new DummyKitchen();
            Bedroom dummyBedroom = new DummyBedroom();

            House house = new House(dummyKitchen, dummyBedroom);

            // this is great, we can use test doubles that are lighter weight.
        }


2. COST OF CONSTRUCTION:
    ------------------
     - To test a method you first need to instantiate an object:
        - Work inside contructors has no seams
            . Can't override 
            . Your test must successfully navigate the constructor maze.
     -  Do as little work in a contructor as possible.

    Recommendation:
        A constructor should do nothing else but assign
        the dependecies to a field.

     Reason:
        - Everything in a constructor is executed every time a 
          class is instantiated, which means even a "small" thing
          that done in a constructor can turn into a big burden.
        - A constructor can not be overriden, so you can override it 
        and use some contents.

    1. EXAMPLE OF A CONTRUCTOR THAT DOES A WORK:
        BAD:
        ----
        class Car {
            Engine engine;
            Car(File file) {
                String model = readEngineModel(file);
                engine = new EngineFactor().create().(model);
            }
        }
        // Testing method would like this:
        public void testNoSeamForFakeEngine() {
            //!! I have using files in unit tests
            File file = new File("test.config");

            // I want to test with fake engine but i can't 
            // since the EngineFactory only knows how to make real engines.
        }

        // Flaw 1:
            Passing a file, when all that is ultimately needed is an engine.
        
        // Flaw 2:
            Every test will need access to a file when a Car constructor
            is called. This is slow, and prevents tests from being true unit test.

        GOOD:
        -----
        class Car {
            Engine engine;

            @Inject
            Car (Engine engine) {
                this.engine = engine;
            }

            @Provides
            Engine getEngine(EngineFactory engineFactory, @EngineModel string model){
                return engineFactory.create(model);
            }
        }

        // Testing method would look like:

        public void testShowsWeHaveCleanDesign() {
            Engine fakeEngine = new FakeEngine();
            Car car = new Car(fakeEngine);

            // Now testing is easy, with the car taking exactly
            // what it needs.
        }


        Tip:
            In production code NO:
                - 'new' operators, 
                - nulls
            In Test code use:
                - new operators
                - nulls

    2. 
        PROBLEM:
        -----
        class PingServer {
            Socket socket;
            PingServer() {
                socket = new Socket(FLAG_PORT.get());
            }
        }

        // Testing method would look like:
        public void testWithDefaultPort() {
            PingServer server = new PingServer();
            // this seems good but it really forces you to mutate
            // gloabl state (the flag) to run on another port. 
        }

        // flaw 1:
            To run the test you'll have to depend on global variable FLAG_PORT
            in order to instantiate the class. this will make your test hard
            as the order of test matters.
        
        // flaw 2:
            Depending on a statically accessed flag prevents you from 
            running tests in parallel. Because parallel running tests would
            change the value of flag.  

        SOLUTION:
        ---------
        class PingServer {
            Socket socket;
            
            @Inject
            PingServer(Socket socket) {
                this.socket = socket;
            }

            new FlagBinder(binder().bind(FlagsClassX.class));

            @Provides
            Socket getSocket(@Named("port") int port) {
                return new Socket(port);
            }
        }

        // Testing method would look like:
        public void testwithNewPort() {
            int customPort = 1234;
            Socket socket = new Socket(customPort);
            PingServer pingServer = new PingServer(socket);
        }


3. GLOBAL STATE:
=================
    Insanity:
        "repeating the same thing and expecting a different result"

    Example 1:
        class X {
            ... come code / fields ...

            X() { ... }

            public int doSomething() { ... }
        }

        int a = new X().doSomething();
        int b = new X().doSomething();

       a == b : yes if they don't share the global states 
       a != b : yes if they do share the global states. 

       // for testing this problematic because when you run 
       // test individually they pass, but when you run 
       // test together, only the first passes.


       // Global state from testing point of view is a REAL problem.
       // because our test cases are affected by the external factors.

        - Multiple execution can produce different result.
            - Flakiness
            - Order of test matters 
            - Can not run tests in parallel
        - Unbounded location of state

    
    Couple of hidden Global states inside the JVM that are hard to test:
        - System.currentTime();
        - new Date();  
        - Math.random();

    Be aware of Deceptive API:
        - APIs that do differently as they seem to do.

    
    Example 2:
        BAD:
        ---
        class AccountView {
            User user;
            AccountView() {
                user = RPCClient.getInstance().getUser();
            } 
        }

        // testing method would look like:

        public void testUnfortunatelyWithRealRPC() {
            AccountView view = new AccountView();
            // heck! We need to connect to real a 
            // RPCClient this test is slow. 
        }

        // from the compiler point of view all it need is a User
        // but it is using RPCClient, and
        // RPCClient may have other dependecies the User doesn't care for.
        // that means the compile time dependecies will much bigger than 
        // what should really be.

        // flaw 1:
            We cannot easily intercept the call RPCClient.getInstance() to return
            a mock RPCClient for testing because Static methods are 
            non-interceptable and non-mockable.

        // flaw 2:
            Why do we need to mock out RPCClient for testing if the class under test
            does not need RPCClient?. AccountView does not persist rpc instance in a field.
            we only need to persist the User.

        // flaw 3:
            every test which needs to construct a class AccountView
            will have to deal with about 2 flaws.
            even if we solve the issue for one test, we don't want 
            to solve them in an other test. 



        GOOD:
        ----
         class AccountView {
             User user;

             @Inject 
             AccountView(User user) {
                 this.user = user;
             }

             @Provides
             User getUser(RPCClient rpcClient) {
                 return rpcClient.getUser();
             }

             @Provides @Singleton
             RPCClient getRPCClient() {
                 return new RPCClient();
             } 
         }

         // test method would look like:
         
         public void testLightWeightAndFlexible() {
             User user = new DummyUser();
             AccountView view = new AccountView(user);

             // Wow! easy to test and and fast with test-double user.
         }


        SINGLETONS ARE GLOBAL STATE:
        ----------------
     
        PROBLEM:
        --------

        class LoginService {
            private static LoginService instance = new RealLoginService();
            
            private LoginService(){}

            static LoginService getInstance() {
                return instance;
            }

            @VisibleForTesting
            static setForTest(LoginService testDouble) {
                instance = testDouble;
            }

            @VisibleForTesting
            static resetForTest() {
                instance = new RealLoginService();
            }
        }

        class AdminDashboard {
            boolean isAuthenticatedAdminUser(User user) {
                LoginService loginService = LoginService.getInstance();
                return loginService.isAuthenticatedAdmin(user);
            }
        }


        // flaw 1:
            As in all uses of static methods, there are no seams to polymorphically 
            change the implementation. your code becomes more fragile and brittle.

        // flaw #2:
            Tests can not run in parallel, as each thread's mutations to shared 
            global state will collide.

        // flaw #3:
            @VisibleForTesting is a hint that a class should be reworked, 
            so that it does not need to break the encapsulation in order
            to be tested.
            Notice how this is removed in the solution. 


        SOLUTION:
        --------

        class LoginService {
            // remove the static instance
            // remove the private constructor
            // remove the static getInstance
        }

        // for Guice DI library.
        bind(LoginService.class)
            .to(RealLoginService.class)
            .in(Scopes.SINGLETON);

        class AdminDashboard{
            LoginService loginService;

            AdminDashboard(LoginService loginService) {
                this.loginService = loginService;
            }

            boolean isAuthenticatedAdmin(User user) {
                return loginService.isAuthenticatedAdmin(user);
            }
        }

        // test method would look like:
        public void testUsingMockLoginService() {
            // testing is now easy we just need to pass in a 
            // test-double LoginService in the constructor.

            AdminDashboard admin = new AdminDashboard(new MockLoginService());

            //... now all test will be small and fast.
        }



4. SERVICE LOCATOR & THE LAW OF DEMETER VIOLATION:

    Law of demeter states that: 
        - each unit should have only limited knowledge about other units.
        - only units closely related to the current unit.
        - each unit should only talk to its friends; don't talk to strangers.
        - only talk to your immediate friends.

    i.e you should not obtain depencies through your depencies.
    
        e.g of LoD violation:
            this.getA().getB().doSomething();

    Service locator:
        - aka Context
        - Better than a Singleton (because you have a single place to instantiate classes.)
            - If you had static look up of services this is an improvement.
              it is tastable but not pretty.
        - Hides true dependencies. 


    Example:

        PROBLEM:
        --------

        class House {
            Door door;
            Window window;
            Roof roof;

            House(Locator locator) {
                door = locator.getDoor();
                window = locator.getWindow();
                roof = locator.getRoof();
            } 
        }

        // notice:
        Local is a class or interface implemented by Door, Window, and Roof classes.
        and that class has methods returns then instance of each class.


        SOLUTION:
        --------
         
         class House {
             Door door;
             Window window;
             Roof roof;

             House(Door d, Window w, Roof r) {
                 door = d;
                 window = w;
                 roof = f;
             }
         }

         // test class would look like:
         class HouseTest {
             Door d = new Door();
             Window w = new Window();
             Roof r = new Roof();

             House h = new House(d, w, r);
         }

         // notice that in for testing we have many choices;
            we can make fake objects, real object, and any other customization we would 
             want to implement.
            - the more the choices you have for testing the better 
                your design is.

    Service locator:
        - mixing the responsibilities
            . lookup
            . Factory 
        - need to have an interface for testing.
        - Anything which depends on service locator now 
            depends on Everything else.


    Making a mockery...:
    ------------

    PROBLEM:
    --------

     class LoginPage {
         RPCClient client;
         HttpRequest request;

         LoginPage(RPCClient client, HttpServletRequest request) {
            this.client = client;
            this.request = request;
         }

         boolean login() {
             String cookie = request.getCookie();
             return client.getAuthenticator().authenticate(cookie);
         }
     }

     // this class looks testable because LoginPage constructor assigns variables
     // but look at LoginPage class more closely, you notice that the LoginPage does not 
     // care about RPCClient and HttpServletRequest, instead it needs cookie
    
    //  which looks like this: this.client.getAuthenticator().authenticate(cookie);
    // this shows the violation of Law of Demeter. (LoginPage class is talking to a stranger.) 
    

    // The testing class would look like:

    class LoginPageTest extends TestCase {
        public void testTooComplicatedThanItNeedsToBe() {
            Authenticator auth = new FakeAuthenticator();
            IMockControl control = easyMock.createControl()
            RPCClient client = control.createMock(RPCClient.class);
            HttpServletRequest request = control.createMock(HttpServletRequest.class);

            Coockie[] cookies = new Cookie[] {new Cookie("g","xyz123")}
            EasyMock.expect(request.getCookies()).andReturn(cookies);
            control.replay();
            LoginPage page = new LoginPage(client, request);

            // assert
            asserTrue(page.login());
            control.verify()
        }
    } 

    // the above under test class is scary and complicated.

    // flaw #1:
        No body actually cares about RPCClient in this class. why do we pass it in?

    // flaw #2:
        No body actually cares about HttpServletRequest in this class.
        why do we need to pass it in?
    
    // flaw #3:
        The cookie is what we need, but we must dig into request to get it.
        For testing, instantiating HttpServletRequest is not a trivial matter.
    
    // flaw #4:
        The Authenticator is the real object of interest, but we have to dig into the 
        RPCClient to get the Authenticator.


    SOLUTION:
    ----------

    class LoginPage {
        String cookie;
        Authenticator authenticator;

        LoginPage(@Cookie string cookie, Authenticator authenticator){
            this.cookie = cookie;
            this.authenticator = authenticator;
        }

        boolean login() {
            return authenticator.authenticate(cookie);
        }
    }

    // test method would look like:
    
    public void testLoginPageMuchEasier() {
        Authenticator fakeAuthenticator = new FakeAuthenticator();
        Cookie cookie = new Cookie("g", "xyz1234");

        LoginPage page = new LoginPage(cookie, fakeAuthenticator);

        // assert
        assertTrue(page.login());

    }
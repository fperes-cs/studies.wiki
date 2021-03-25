Spring

@Autowired: only required when injecting dependencies with setter or property. Since Spring 5, not required when injecting dependencies through class constructor. This means constructor injection is obviously put forward by the Spring developers as the best method for injection.

@Component: base annotation used to flag a class to be recognized by Spring. Dependency injection will only occur on a @Component for example.
@Service = @Component
@Repository and @Controller are @Component

@Repository = @Component too ?

@Controller: only bring something new with spring (boot) MVC ?
We want to structure our code buy domains. In almost every case all code for a domain goes in one package like `org.dicadeveloper.weplantaforest.reports.co2`. Where all code related to co2 report calculation goes in. You can make such domain as fine grained as you want. Having everything for users under `*.users` could be to much but could also make sense. This depends on your arguments mainly ;-). But what we really don't want to have is several containers for controllers and entities and ... Where everything that is a controller or entity is goes in so that we end up with a lot together unrelated classes in a package. We don't want a trash can for plastic, class and food for all people instead we want a trash can for all trash from one person and if necessary we differentiate inside that trash can.

1. Define your set of REST calls if necessary in [annypoint|https://anypoint.mulesoft.com/apiplatform/dica-developer] for your domain
2. Create a package your domain e.g. `org.dicadeveloper.weplantaforest.projects`
3. Create your entity, controller, DTO, repository and service for your domain
```java
@Entity
@Table(name = "Plant")
public class Project implements Base {
    
    @Id
    @GeneratedValue
    @Column(name = "_plantId")
    private long _id;

    @Override
    public long getId() {
        return _id;
    }

    public void setId(long id) {
        _id = id;
    }
}
```
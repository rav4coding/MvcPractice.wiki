

# 1. Solution/projects structure

<img width="767" height="366" alt="image" src="https://github.com/user-attachments/assets/b59cb8c4-2307-4fd4-9519-b50fdf89f10a" />

* UCHealthWebApp is a Web application C# ASP.NET MVC. 
* UCHealthWebAPI is a Web API application.
* SQL Server is data storage.

# 2. Object models

<img width="1009" height="290" alt="image" src="https://github.com/user-attachments/assets/7b2d0f62-ea8b-48b1-89ea-748107d7734a" />

* Each project has their own data object model. They must be independence.
* * WebAPI has entity models that works with database.
* * WebApp has view models that binds to UI.

* WebAPI & WebAPP communicate by DataContract models in the middle.

## 2.1 Use AutoMapper to convert data between models.
1. Nuget package: **AutoMapper**
2. Declare in Program.cs for application that uses Dependency Injection
`builder.Services.AddAutoMapper(typeof(Program).Assembly);`

3. Implement the PateientProfile

```csharp

using AutoMapper;

public class PatientProfile : Profile
{
    public PatientProfile ()
    {
        // Define the mapping from PatientEntity(Source) to PatientDto(Destination)
        CreateMap<PatientEntity, PatientDto>()
            // Custom mapping for 'FullName'
            .ForMember(dest => dest.FullName, opt => opt.MapFrom(src => src.FirstName + " " + src.LastName))

            // Custom mapping for 'Age' (a calculation)
            .ForMember(dest => dest.Age, opt => opt.MapFrom(src => DateTime.Today.Year - src.DateOfBirth.Year));


        CreateMap<PatientDto, PatientViewModel>();
        // If the property names are the same or no calculation/logic, it doesn't require any extra config here


    }
}

```
 


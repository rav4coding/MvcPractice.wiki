

# 1. High level diagrams

## 1.1 Solution/projects structure

<img width="767" height="366" alt="image" src="https://github.com/user-attachments/assets/b59cb8c4-2307-4fd4-9519-b50fdf89f10a" />

* UCHealthWebApp is a Web application C# ASP.NET MVC. 
* UCHealthWebAPI is a Web API application.
* SQL Server is data storage.

## 1.2 Flows

<img width="1476" height="542" alt="image" src="https://github.com/user-attachments/assets/7fa58073-c830-4aea-aeb1-8b3dc8145e30" />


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

3. Implement the PatientProfile

```csharp

using AutoMapper;

public class PatientProfile : Profile
{
        public PatientProfile()
        {

            CreateMap<PatientDto, PatientListViewModel>()
                // Custom mapping for Ignore some properties
                //.ForMember(dest => dest.FootprintInformation, opts => opts.Ignore())

                // Custom mapping for 'FullName'
                //.ForMember(dest => dest.Name, opt => opt.MapFrom(src => src.FirstName + " " + src.LastName))

                // Custom mapping for 'Age' (a calculation)
                //.ForMember(dest => dest.Age, opt => opt.MapFrom(src => DateTime.Today.Year - src.DateOfBirth.Year))

                // Custom mapping for complex rules
                .AfterMap(AfterMapToPatientViewModel);

            CreateMap<PatientDto, PatientDetailsViewModel>();
            // If the property names are the same or no calculation/logic, it doesn't require any extra config here

        }

        private void AfterMapToPatientViewModel(PatientDto src, PatientListViewModel des)
        {
            if (src == null || des == null) throw new ArgumentException();
            // complex calculation/logic/different property name..


        }
}

```
 
4. Do mapping/converting data

```csharp

    public class PatientApiService: IPatientApiService
    {
        private readonly HttpClient _httpClient;
        private readonly IMapper _mapper;
        public PatientApiService(IMapper mapper, HttpClient httpClient)
        {
            _httpClient = httpClient;
            _mapper = mapper;
        }

        public async Task<IEnumerable<PatientListViewModel>> GetPatientsAsync()
        {
            // 1. Call API and deserialize directly into the shared DTO
            var dtos = await _httpClient.GetFromJsonAsync<IEnumerable<PatientDto>>("api/Patients");

            // 2. Map DTOs to UI-specific View Models
            var output = dtos?.Select(d => _mapper.Map<PatientListViewModel>(d));

            return output ?? Enumerable.Empty<PatientListViewModel>();
        }

        public async Task<PatientDetailsViewModel> GetPatientDetailsAsync(int id)
        {
            // 1. Call API and deserialize directly into the shared DTO
            var dto = await _httpClient.GetFromJsonAsync<PatientDto>($"api/Patients/{id}");

            if (dto == null)
                throw new Exception($"Patient not found( id = '{id}').");

            // 2. Map DTO to UI-specific View Model
            return _mapper.Map<PatientDetailsViewModel>(dto);
        }
    }

```

# 3. Smoke tests
# 4. Deployment notes


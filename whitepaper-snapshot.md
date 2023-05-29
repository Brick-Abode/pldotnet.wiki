   <#43#>printfolios=true<#43#>

  <#1232#>Abstract<#1232#>:

   pl/dotnet is a free software project that extends PostgreSQL to support
   stored procedures and functions for the .NET platform, including both
   C# and F#. In our tests it is the fastest procedural language in
   PostgreSQL, and it has the widest range of unit testing. It natively
   supports 38 out of 46 standard user types, the widest range of any
   external procedural language in PostgreSQL. We hope to make it the best
   procedural language in PostgreSQL and the best implementation of .NET
   stored procedures in any database; important work remains. We here
   present our work for consideration and feedback.

                  The pl/dotnet extension to PostgreSQL, v0.9

   Todd Lewis
   [1]tlewis@brickabode.com

   Key words and phrases: PostgreSQL, .NET;SPMnbsp; pl/dotnet, C#, F#,
   stored procedures
     __________________________________________________________________

                                  Introduction

   PostgreSQL is an extensible, open-sourced object-relational database
   management system~[#PostgreSQL2022##1###]. .NET (also
   <#52#>Dotnet<#52#>)~[#DotNet2023##1###] is an open-sourced,
   cross-platform development framework including a JIT-compiler, a
   high-performance runtime, and support (including cross-calling) for
   multiple languages, including both C# (an object-oriented dialect of C)
   and F# (based on Ocaml, an object-oriented dialect of ML.)

   The PostgreSQL project includes support for user-defined functions,
   stored procedures, and triggers. These can be implemented in a number
   of languages, including SQL, C, TCL, Perl, and Python in the standard
   distribution~[#PostgreSQL2022##1###], and Java~[#PLJava##1###],
   Lua~[#PLLua##1###], and R~[#PLR##1###] outside of the standard
   definition.

   The pl/dotnet project extends PostgreSQL to support user functions,
   procedures, and DO blocks. for the .NETplatform, including both C# and
   F#. We have achieved native representation for 38 of out of 46
   PostgreSQL user types, plus their arrays, the widest range of any
   external procedural language in PostgreSQL. In our benchmarks we are
   the fastest external procedural language in PostgreSQL.

   We were motivated to add .NET support to PostgreSQL for several
   reasons:

   First, .NET is a great platform for building servers. The .NET runtime
   is perhaps the best garbage-collected, multi-threaded runtime in the
   world, with good scalability and the ability to run on all modern
   operating systems. .NET has interesting native compilation features.
   ASP.NET[2]^ is a powerful framework for building web apps. Our company,
   Brick Abode, has developed servers in this framework for many years and
   is interested in the ability to run code easily and well as stored
   procedures.

   Second, .NET includes F#, a strongly-typed functional programming of
   the ML family. We are interested in the research potential of using
   functional programming in a relational database environment, so we have
   full support in pl/dotnet for F#, making pl/dotnet (to our knowledge)
   the only stored procedure implementation on a relational database with
   full support for a functional programming language with Hindley-Milner
   type inference.

   Third, programmers have long used stored procedures in their
   architectures for performance and security, but doing so is difficult
   because of the environmental differences between traditional
   programming and database programming: managing the software development
   life-cycle is difficult, calling stored procedures can be tedious, and
   SQL-based stored procedure languages such as Oracle's PL/SQL[3]^ ,
   Sybase and Microsoft's T-SQL[4]^ , and IBM's SQL PL[5]^ often require
   cross-team cooperation between developers and database administrators
   on the software development, creating project overhead.

   We think these problems can be mostly or completely solved through
   technical innovation. Modern languages such as C# give developers tools
   which are in theory sufficient to eliminate this friction and allow
   automated software deployment into the database environment, creating a
   seamless developer experience.

   Our project hopes to make this dream a reality, allowing developers to
   easily move the code to the data instead of forcing the data to come to
   the code. We think this would make the world a better place.

   To make that happen, we want pl/dotnet to be the best stored procedure
   languages for PostgreSQL and the best .NET stored procedure language in
   any database. We also want to improve the overall ecosystem within
   PostgreSQL for stored procedure languages.

   Specific goals include:
     * complete support for all standard PostgreSQL data types
     * support for all aggregate types: ranges, arrays, sets, records
     * rich support for C# and F#, including clear and detailed compiler
       error messages
     * high performance
     * memory safety
     * compatibility with Npgsql, the existing .NETPostgreSQL client
       library
     * limited compatibility with the C# stored-procedure support in MS
       SQL Server and IBM DB/2
     * full support, via the standard Npgsql API, for calling PostgreSQL
       from .NETfunctions via the Server Programming Interface (SPI)
     * leveraging PostgreSQL's rich security model
     * comprehensive testing
     * good configurability
     * an improved the PostgreSQL ecosystem for other procedural languages
       via shared testing and cooperation

                                   pl/dotnet

   For context, we first present a feature summary, both currently
   supported and planned for the future. All items in this list are
   explained in more detail later in the paper.

     * Current support:
          + Languages: C# and F# both fully supported
          + Datatypes: 38 out of 46 PostgreSQL user (non-system) data
            types, plus their arrays
          + All data types are nullable
          + Code can be entered directly via CREATE FUNCTION or,
            alternatively, loaded from a pre-compiled assembly
          + Performance is very good in our benchmarks, surpassing all
            other external PL implementations
          + Testing: we have 820 unit tests; all types, plus their arrays
            and nulls, are fully unit-tested in both C# and F#
          + Security: Code for each function is isolated in a .NETAssembly
            Load Context, providing some security protection
     * Future support:
          + Datatypes: four types need to be added: multirange (of which
            there are five), enumerated, numeric, and composite
          + SPI: basic SPI is privately working, but we want to make it
            100 Npgsql-compatible
          + Triggers: we have triggers prototyped and will implement them
            fully
          + Set-Returning Functions: will be mapped to
            IEnumerable;SPMlt;T;SPMgt; for both C# and F#
          + Output parameter support

Data type support

   PostgreSQL has a rich type system, with 46 user types in the main
   distribution. Any mapping of these types into a programming language is
   going to face choices and numerous challenges about how to map them,
   especially for intricate types such as datetimes.

   Fortunately, there exists a widely-used mapping of PostgreSQL types
   into .NET: the Npgsql[6]^ client library, with nearly 70,000 lines of
   code, handles these conversions quite responsibly and is already in
   widespread use.

   We embraced Npgsql compatibility as our goal and leveraged it to map
   the types from PostgreSQL to .NET. This not only accelerated our
   project, but it also ensured compatibility of .NETcode run as an
   external client or as an internal stored procedure. This helps us with
   our strategic goal of making code mobility as effortless for the
   programmer as possible.

   While we expect our code size to increase as we add more features, you
   can clearly see the advantage this approach gives us in Table
   [7]#table:LOC#76>, which compares our code size to that of other
   Procedural Language implementations in PostgreSQL[8]^.

   CAPTION: Table 1: Lines of code for various PostgreSQL PL
   implementations

   gray!25 PL implementation Lines of code ;SPMnbsp; ;SPMnbsp;
   pl/java                   54984         ;SPMnbsp; ;SPMnbsp;
   pl/v8                     29526         ;SPMnbsp; ;SPMnbsp;
   pl/pgsql                  13614         ;SPMnbsp; ;SPMnbsp;
   pl/lua                    13008         ;SPMnbsp; ;SPMnbsp;
   pl/python                 4535          ;SPMnbsp; ;SPMnbsp;
   pl/r                      4413          ;SPMnbsp; ;SPMnbsp;
   pl/dotnet                 4040          ;SPMnbsp; ;SPMnbsp;
   pl/perl                   2741          ;SPMnbsp; ;SPMnbsp;
   ;SPMnbsp;                 ;SPMnbsp;     ;SPMnbsp; ;SPMnbsp;

   Table [9]#table:pldotnet_support_types#88> lists the PostgreSQL data
   types support by pl/dotnet, which use exactly the same type mapping as
   Npgsql. (The type names are sometimes different in F#.)

   CAPTION: Table 2: pl/dotnet support types.

   gray!25 PostgreSQL             pl/dotnet             ;SPMnbsp; ;SPMnbsp;
   BIT                BitArray                          ;SPMnbsp; ;SPMnbsp;
   BOOL               bool                              ;SPMnbsp; ;SPMnbsp;
   BOX                NpgsqlBox                         ;SPMnbsp; ;SPMnbsp;
   BPCHAR             string                            ;SPMnbsp; ;SPMnbsp;
   BYTEA              byte[]                            ;SPMnbsp; ;SPMnbsp;
   CIDR               IPAddress Address, int Netmask    ;SPMnbsp; ;SPMnbsp;
   CIRCLE             NpgsqlCircle                      ;SPMnbsp; ;SPMnbsp;
   DATE               DateOnly                          ;SPMnbsp; ;SPMnbsp;
   FLOAT4             float                             ;SPMnbsp; ;SPMnbsp;
   FLOAT8             double                            ;SPMnbsp; ;SPMnbsp;
   INET               IPAddress Address, int Netmask    ;SPMnbsp; ;SPMnbsp;
   INT2               short                             ;SPMnbsp; ;SPMnbsp;
   INT4               int                               ;SPMnbsp; ;SPMnbsp;
   INT8               long                              ;SPMnbsp; ;SPMnbsp;
   INTERVAL           NpgsqlInterval                    ;SPMnbsp; ;SPMnbsp;
   JSON               string                            ;SPMnbsp; ;SPMnbsp;
   LINE               NpgsqlLine                        ;SPMnbsp; ;SPMnbsp;
   LSEG               NpgsqlLSeg                        ;SPMnbsp; ;SPMnbsp;
   MACADDR            PhysicalAddress                   ;SPMnbsp; ;SPMnbsp;
   MACADDR8           PhysicalAddress                   ;SPMnbsp; ;SPMnbsp;
   MONEY              decimal                           ;SPMnbsp; ;SPMnbsp;
   PATH               NpgsqlPath                        ;SPMnbsp; ;SPMnbsp;
   POINT              NpgsqlPoint                       ;SPMnbsp; ;SPMnbsp;
   POLYGON            NpgsqlPolygon                     ;SPMnbsp; ;SPMnbsp;
   TEXT               string                            ;SPMnbsp; ;SPMnbsp;
   TIME               TimeOnly                          ;SPMnbsp; ;SPMnbsp;
   TIMESTAMP          DateTime                          ;SPMnbsp; ;SPMnbsp;
   TIMESTAMPTZ        DateTime                          ;SPMnbsp; ;SPMnbsp;
   TIMETZ             DateTimeOffset                    ;SPMnbsp; ;SPMnbsp;
   UUID               Guid                              ;SPMnbsp; ;SPMnbsp;
   VARBIT             BitArray                          ;SPMnbsp; ;SPMnbsp;
   VARCHAR            string                            ;SPMnbsp; ;SPMnbsp;
   XML                string                            ;SPMnbsp; ;SPMnbsp;
   Ranges                                               ;SPMnbsp; ;SPMnbsp;
   DATERANGE          NpgsqlRange;SPMlt;DateOnly;SPMgt; ;SPMnbsp; ;SPMnbsp;
   INT4RANGE          NpgsqlRange;SPMlt;int;SPMgt;      ;SPMnbsp; ;SPMnbsp;
   INT8RANGE          NpgsqlRange;SPMlt;long;SPMgt;     ;SPMnbsp; ;SPMnbsp;
   TSRANGE            NpgsqlRange;SPMlt;DateTime;SPMgt; ;SPMnbsp; ;SPMnbsp;
   TSTZRANGE          NpgsqlRange;SPMlt;DateTime;SPMgt; ;SPMnbsp; ;SPMnbsp;
   ;SPMnbsp;          ;SPMnbsp;                         ;SPMnbsp; ;SPMnbsp;

   pl/dotnet supports all of the range data types in PostgreSQL. We
   skipped multirange support for the time being and intend to add it in
   the future.

  Arrays and Nulls

   All supported data types also support arrays of that type, be they
   single-dimensional or multi-dimensional. We currently do that via the
   Npgsql convention of mapping them to Array;SPMlt;Type;SPMgt;, but that
   type mapping is cumbersome and expensive compared to the somewhat
   different Type[] representation.

   The source of this problem is an unfortunate design choice in
   PostgreSQL, which tracks types according to their OID. Each datatype
   has a corresponding array datatype, with its own OID, but this OID does
   not encode the dimensionality of the array; thus, all arrays in
   PostgreSQL may be of arbitrary dimension[10]^, regardless of which
   dimension they were declared with. You can see this reflected in the
   PostgreSQL manual:

   [figure]<#147#>labelformat=empty<#147#>

   CAPTION: <#1452#>Figure<#1452#> 1: <#1453#>[11]Postgresql Manual, Ch.
   8.15, Arrays<#1453#>

   #figure148#

   Because Npgsql cannot know the dimensionality of the arrays it will
   receive in a client context, it must use an object representation which
   can handle any dimensionality; this is cumbersome in development and
   slow in execution. However, since we are operating in a stored
   procedure context instead of a client context, we have another option
   available to us.

   PostgreSQL does not directly tell us the dimensionality of the array,
   merely giving us the array OID instead, but we also have access to the
   raw SQL function definition in the database via the
   pg_get_functiondef() function. By re-parsing the function definition,
   we can see what dimensionality the user specified when they created the
   function. Armed with this, in cases where the input array does not
   match the specified dimensionality, we can return an error, and
   otherwise we can pass an appropriately-dimensioned array to the user
   function. In this way, we can use the fast, unboxed representation
   (<#331#>int[][]<#331#>) instead of the Npgsql-standard object
   representation (<#332#>Array;SPMlt;int;SPMgt;<#332#>.)

   This behavior would be more strict than the standard PostgreSQL
   behavior, and it would not be fully compatible with Npgsql, so we would
   probably require developers to explicitly choose it. However, it would
   be safer than the standard behavior, and it would be easier to code
   for, and it would have much better performance. We anticipate
   implementing this behavior in a future release, and we are very hopeful
   for its performance benefits.

   All types in PostgreSQL are nullable by default, so our default
   handling is to map parameters to the nullable type (T?) in .NET, which
   is similar to a Maybe type in Haskell. For PostgreSQL functions that
   are defined as STRICT, the function will not be invoked with null
   values, so in that case we map the type to the simpler T type. We hope
   to make this behavior configurable for the developer in the future.

Parameter Modes

   pl/dotnet currently supports only parameter input, not parameter
   output. Thus, we consume both IN and INOUT parameters, but it is not
   currently possible to output an INOUT parameter. We silently skip OUT
   parameters. This handling matches the current handling in pl/python.

   .NET supports output parameters, and we anticipate fully supporting
   value output for both INOUT and OUT parameters.

Function, Procedure, DO, Trigger

   PostgreSQL has several ways that code can be invoked from a procedural
   language:
    1. As a user function (<#333#>CREATE FUNCTION<#333#>), taking
       parameters and returning a value.
    2. As a procedure (<#334#>CREATE PROCEDURE<#334#>), taking arguments
       but not returning a value.
    3. As a <#335#>DO<#335#> block, creating a transient anonymous
       function in a procedural language.
    4. As a trigger (<#336#>CREATE TRIGGER<#336#>), which is a function
       called when certain database events happen.

   pl/dotnet currently supports user functions, procedures, and DO blocks.
   Triggers are partially supported but unreleased, and we anticipate
   fully supporting them soon.

Using Both Code and Assemblies

   Traditional PostgreSQL procedural languages, such as pl/pgsql and
   pl/python, support creating user functions by passing the code as part
   of the declaration of the function.

   Alternatively, PostgreSQL's pl/java, along with the .NET(CLR)
   implementations in Microsoft's SQLServer and IBM's DB2, support loading
   a function from a pre-compiled assembly (<#337#>.dll<#337#> or
   <#338#>jar<#338#>) file.

   pl/dotnet supports both modes. First, here are examples of directly
   entering the code in both C# and F#:

   #listing182#

   #listing187#

   Second, here is an example of loading the function from a DLL, which
   shoud work for any .NET language.

   #listing192#

   PostgreSQL does have support for declaring the library from which to
   load a function, but only for natively-compiled (that is, C) functions.
   For other Procedural Languages, the PostgreSQL parser currently does
   not pass the file location to the language handler, as this was not an
   anticipated use case. For newer language handlers like pl/dotnet and
   pl/java, which also support loading code from external
   libraries/archives/assemblies, this would be a nice feature for
   PostgreSQL to provide, and we are interested in submitting this change
   upstream to PostgreSQL.

Platform support

  Operating systems and CPU

   pl/dotnet is developed on Linux and has been fully tested on both x86
   and ARM CPUs, suggesting the absence of any obvious endianness bugs.

   Our build environment is container-based, allowing us a stable and
   repeatable build environment. We build on Bullseye[12]^, version 11 of
   the Debian Linux distribution. We use the system dpkg versions of both
   .NETand PostgreSQL.We build, install, and test a standard debian
   package (<#200#>dpkg<#200#>).

   Both PostgreSQL and .NET work on both Windows and macOS, and we would
   like for pl/dotnet to do the same; given that we have few system
   dependencies in the code, and those are very standard, we do not
   anticipate any significant problems in adding support for those
   operating systems. However, given that most PostgreSQL usage is on
   Linux, we decided that prioritizing Linux support and leaving the other
   platforms until later made sense; our focus for now is on growing the
   system's functionality, not expanding its range of support.

   We welcome code contributions to support pl/dotnet on other Linux
   distributions and on other operating systems.

  Postgresql versions

   We support PostgreSQL versions 10, 11, 12, 13, 14, and 15. Currently,
   all features are supported for all PostgreSQL versions, and the only
   anticipated exception to that support is multirange, which was added in
   PostgreSQL v14, and which we intend to add support for soon.

  .NET versions

   We currently develop against .NETversion 6. We are currently adding
   .NETversion 7 support, and it will not be difficult. Support for older
   versions of .NETwould also not be difficult, but we currently have no
   need for it.

Security

   Security in pl/dotnet is limited. We use separate Assembly Load
   Contexts[13]^ for each stored procedure, which provides some level of
   isolation between them: they exist in separate namespaces and generally
   do not have access to each other's code or data, or that of the
   underlying system.

   Thus, there is no straightforward way for stored procedures to
   interfere with PostgreSQL, but it might be possible to do so with
   not-straightforward paths. We could marginally improve the security of
   the system by reducing the set of libraries available to stored
   procedures, but even this would not be a guarantee.

   Microsoft previously attempted to provide these guarantees in dotnet
   with AppDomain[14]^ but eventually gave up and (rightly) deprecated it.
   The number of potential avenues of attack are simply too great to be
   able to secure with certainty unless the platform is designed from the
   ground up to provide such security, and almost no modern language
   runtimes were engineered in that way.

   This problem is faced by every stored procedure language, and unless
   the language provides air-tight guarantees as to its security, then we
   think that skepticism regarding such assurances is warranted. Few
   languages in existence provide such guarantees, and we do not think
   that any of the current stored procedure languages qualify; only pl/tcl
   even makes such a claim, and while we respect their design, we would
   still probably not fully trust it for security-critical usage.

   The fundamental problem is that stored procedures are executing inside
   of the PostgreSQL server's memory space, and the operating system and
   CPU provide no memory protection between the stored procedures and the
   database. This is the fundamental tradeoff to be made in order to get
   the increased performance which stored procedures provide.

   Even with these limitations, we think there is a security argument to
   be made for this approach. In the normal use case, database clients
   cannot easily interfere with PostgreSQL's internal operation, but they
   have access, usually unrestricted, to modify or delete the data

   We here should think about why PostgreSQL's integrity is important. It
   is unusual that an attacker wishes to use one application to subvert
   the server in order to access to another database, because most
   databases are not shared in the modern environment. Thus, the only
   function which is served by PostgreSQL's integrity is to enforce the
   security restrictions on the application's database.

   In an environment where the client has unfettered read/write access to
   the database, and that is the common case, the integrity of PostgreSQL
   is not important, because an attacker who has subverted the client
   already has full access.

   It is generally easier to subvert the security of a client process, for
   example in a public-facing web server, than it is to subvert the
   security of the database or the stored procedures which it holds. By
   trusting a limited set of code inside of the database, it is possible
   to dramatically limit the trust one needs to extend to the database
   client, which is generally larger, more exposed, and more difficult to
   secure. Because the client no longer needs unrestricted write access to
   the database, this change will usually yield an improvement in overall
   security, often a dramatic one.

   For this reason, we feel good about the security implications of our
   design for many classes of users.

   Stored procedure authors must be the final arbiters of their security
   tradeoffs. They should, as always, take care that their code not
   introduce means to be subverted by malicious input. This is easier in a
   memory-safe environment like .NET.

   Security-critical applications do exist, and we are interested in
   serving them. If we do so, then it will be via a sidecar, a separated
   operating system process context with full memory protection, using
   message passing or shared memory to communicate to the database server
   on the same host operating system. Unless and until such a system is
   built, we recommend thoughtful evaluation of whether the security of
   the current system is appropriate to your application. For most current
   applications, we think that it can be.

Codebase Quality

   In order to improve our codebase quality, we have built unit tests for
   all supported datatypes, their arrays, and null handling in C#. We
   currently test a limited but representative range of datatypes in F#
   and anticipate extending that test support to full coverage in the
   future.

   We use three static analysis tools:
    1. Cpplint[15]^ is a static code checker for C and C++.
    2. StyleCop[16]^ is a static code analysis tool. Formerly a standalone
       tool, it was refactored to become a series of Roslyn plugins.
    3. SonarLint[17]^ is a code quality and security static analysis tool
       with almost 5000 rules.

   C and C# code in pl/dotnet is clean under the cpplint, StyleCop, and
   SonarLint checks.

   Source code in pl/dotnet, both C and C#, is documented using Doxygen,
   and the generated documents are reasonably complete in explaining the
   system.

Future Features

   PostgreSQL supports stored procedures themselves making SQL calls back
   into the database via the Server Programming Interface (SPI). We have
   an initial implementation of SPI, but it is not very safe at the
   moment, so we chose not to include it in the first version.

   Our intention is to map SPI to a fully-conformant Npgsql connection
   object, which should again maximize compatibility between code run in a
   client context and code run in a stored procedure context.

   We do not currently support dynamic database types, such as enums,
   composites, domain types, and other user-defined types. Npgsql does
   support them, and we intend to add them in the future, but their
   handling is somewhat delicate, so we chose to ship the first version
   without them. We also do not support the Numeric type.

   PostgreSQL supports set-returning functions (SRFs), which lazily return
   a potentially-infinite set of values. This database functionality maps
   nicely to the IEnumerable;SPMlt;T;SPMgt; interface in C# and
   seq;SPMlt;'T;SPMgt; in F# (the ML idiom which in F# is just an alias
   for IEnumerable;SPMlt;T;SPMgt;.)

   We have a prototype implementation of SRFs which supports returning
   both finite and infinite sets and includes careful garbage collection
   of the iterator. (Especially for inifinite sets, the database must tell
   you when it is done consuming values, and you then must destroy the
   iterator in order not to leak memory.) We anticipate fully supporting
   SRFs soon.

   We plan to give developers more control over code isolation by placing
   each DLL in its own AssemblyLoadContext. Thus, code from the same DLL
   can share state, while functions are otherwise isolated from each
   other. This will let users control data sharing between their functions
   by controlling which DLLs hold their functions.

   Our automated tests cover not only C# and F#, but also numerous other
   stored procedure languages. We hope to share these in more polished
   form for use by other PL teams and to facilitate cooperation across the
   PostgreSQL PL community.

                              .NET implementation

Architecture

   Any stored procedure language in PostgreSQL is going to have some mix
   of C code and language-specific code, and there are choices to be made
   in where and how you express functionality. We liked the increased
   safety of working in C#, and we valued the richer set of programming
   tools, so our decision was to keep the C code to a minimum and use C#
   wherever possible handle the transfer of data into and out of user
   functions.

   This stands in contrast to some other PL implementations, and pl/python
   is an interesting example. pl/python is implemented entirely in C, and
   we have learned much from it. The Python C API is very good, but it is
   still C. Having been built in C, pl/python must pay careful attention
   to manual memory management, and building objects is tedious. Despite
   our having a much wider range of native data type support than
   pl/python, we only have 25 as many lines of C code, 1123 versus 4533.
   (Adding SPI support, our only major missing feature, should add only a
   few hundred lines of code.) Since C# is still compiled via the .NET
   JIT, and the CLR must be used anyway we do not sacrifice much
   performance this way. Further, with our code generation strategy, we
   actually have a superior execution path to C engines such as
   pl/python's, and our performance is superior, despite building most of
   our logic in C#. For these reasons, we think keeping most handling in
   C# is a good design decision for us.

   Every piece of data in PostgreSQL is expressed in a datum, and each
   datum has an Object IDentifier (<#344#>OID<#344#>) for its type. (This
   OID is not in the datum at runtime; it is in the type definition for
   the function at compile time.) For each data type, pl/dotnet has a pair
   of small C function whose purpose is to get the values out of the datum
   to .NET (called InputValue()) and then back from .NET into the datum
   (called OutputValue().) All of the remaining handling is then done in
   C#. This also has the nice effect of keeping both C code and unsafe C#
   code to a minimum; they are strictly limited to getting data into and
   back out of .NET.

   When a function is created, pl/dotnet creates two assemblies: the
   UserHandler, and the UserFunction. The UserFunction is a minimal
   wrapper around the user's code, or in cases where the user has loaded
   the function from a pre-compiled assembly, then it is just that
   assembly. The UserHandler is responsible for marshalling values out of
   the database, calling the UserFunction, and then returning the result
   values back into the database.

   Among PostgreSQL PL implementations, we are unique in generating and
   compiling custom code for each user function. This gives us two
   advantages. First, we specialize the possible universe of type
   conversions to the specific ones we need at the time of function
   creation, not at runtime. Second, this minimal codepath is then
   compiled. Both of these factors contribute to our unusually fast
   execution time.

   Another nice feature of this architecture is that, because the
   UserHandler is so cleanly separated from the UserFunction, support for
   pre-compiled DLLs was straightforward. Further, it makes F# support
   easy, because we can reuse the C# implementation of the UserHandler and
   need only compile the UserFunction in F#, which is then easily callable
   from C#.[18]^

   Adding other .NETlanguages would be similarly easy, and if someone
   would like to pay us a sufficient quantity of money, then we would be
   willing to add Visual Basic support, but otherwise such support is not
   currently planned.

   When a function is called from PostgreSQL, C builds an array of
   datums[19]^ with the function arguments and passes them to C#. C# knows
   the type of each argument from when the function was created, and it
   calls the corresponding handlers for each type to convert it from a
   PostgreSQL datum to a .NETvalue. The C# handler handles NULLs and
   arrays, and this code is nicely generic.

   After those values have been passed to the user function, the return
   value follows the reverse path through the type handler to create a
   PostgreSQL result datum, which is then returned to the database.

Compilation and caching

   Both C# and F# make use of a template file which is then customized.
   Users can optionally inspect the generated code.

   pl/dotnet uses the the .NET Compiler Platform SDK, aka
   Roslyn[20]^[21]^, which is a set of compiler tools to compile C# to an
   in-memory assembly. Roslyn exposes the entire compiler pipeline to the
   application, providing us various features when compiling user
   functions, including:

     * extensive code checking
     * informative error messages, including correct line numbers
     * ability to rewrite the code in the AST if needed
     * code inspection, including metadata
     * fine-grined control over library availability

   We use F# Compiler Services (<#230#>FCS<#230#>)[22]^ in a similar way
   to dynamically compile F# user functions into an assembly. For
   historical reasons, the facilities offered by FCS are not identical to
   Roslyn, but they are generally comparable.

   The generated code is then compiled into in-memory assemblies. If a
   pre-compiled assembly/DLL has been used, then that is loaded alongside
   the generated UserHandler. For F#, we support doing this with both
   dynamic assemblies and normal assemblies. These assemblies are loaded
   into an Assembly Load Context, which provides limited isolation of one
   function from another and also from the core system.

   The resulting assembly context is then cached for reuse on subsequent
   calls. If the function has been dropped from the cache, either by a
   cache replacement or by a database restart, then we will transparently
   re-compile and the function the next time that it is called, again
   caching the result.

Strings

   pl/dotnet currently assumes that all PostgreSQL strings are encoded in
   utf8, which is a superset of ASCII. PostgreSQL supports other character
   encodings, and we could extend our support for them, but utf8 is the de
   facto standard today, so alternative encodings are mostly of historical
   interest, making this functionality not urgent.

   .NET spans let you create an object from only a pointer and a length,
   leaving the contents where they lie rather than requiring that they be
   copied.[23]^ Strings in pl/dotnet are handled via a ReadOnlySpan, which
   is inexpensive and generally a nice interface.

   Given its history as a Windows platform, .NET has a long history of
   using utf16 as its default string encoding. Mono, the .NETcompatible
   framework which was long the default on Linux, mostly used utf8, and
   modern .NET on Linux does as well. The details of string encoding on
   different platforms and in different circumstances in .NET are
   complicated and evolving, and we are not confident that we understand
   .NETs internal behavior fully; it remains an active topic of
   investigation for us.

   We did implement careful utf8/utf16 conversion for all strings, only to
   discover that it was unnecessary on Linux. We have left it in place for
   now, in anticipation of adding Windows support in the future, where it
   will be needed.

Applying PL/DOTNET with C#

   We present a sample function to show the different parts of the system
   working together. We use Int16 and Int32 as the simplest examples
   possible, letting us concentrate on the control flow rather than the
   complexity of the type conversion. Some of the minor details have been
   simplified for presentation.

   First is the SQL definition of the function; this is how the user will
   create the function in PostgreSQL.

   #listing236#

   Here is a UML sequence diagram explaining the relative calls between
   PostgreSQL, the C portion of pl/dotnet, the C# portion of pl/dotnet,
   and the user-supplied function.

   CAPTION: <#1482#>Figure<#1482#>: <#1483#>Figure : pl/csharp Sequence
   Diagram<#1483#>

   Image pldotnet-sequence-diagram

   Here is the generated C# code. Datum, which is handled as a void* in C,
   is handled as an IntPtr in C#.

   #listing248#

   Here is the generic conversion code, which handles NULLs and wraps the
   type-specific conversion code:

   #listing256#

   Here is the relevant integer-specific conversion code.

   #listing264#

   Here is the C code, which uses the relevant PostgreSQL macros (etc) for
   Datum conversion. These would have been tedious and error-prone to
   implement as unsafe C# code, in addition to being fragile to upstream
   changes in PostgreSQL, so instead we built C wrappers for them.

   #listing272#

   As you can see, the minimum of processing is done in C, and everything
   else is handled in C#. For this reason, each datatype has a pair of C
   handlers (input and output) in <#354#>src/pldotnet_conversions.c<#354#>
   and a corresponding pair of C# wrappers in
   <#355#>dotnet_src/TypeHandlers/<#355#>.

                              Results and Analyses

   We have built automated testing for over a hundred features across a
   range of other PostgreSQL procedural languages:

   CAPTION: Table 3: Comparison between PSQL Procedural Languages.

   gray!25 language  # tests  ;SPMnbsp; ;SPMnbsp; ;SPMnbsp;
   java             115       ;SPMnbsp; ;SPMnbsp; ;SPMnbsp;
   lua              102       ;SPMnbsp; ;SPMnbsp; ;SPMnbsp;
   perl             110       ;SPMnbsp; ;SPMnbsp; ;SPMnbsp;
   pgsql            109       ;SPMnbsp; ;SPMnbsp; ;SPMnbsp;
   python           118       ;SPMnbsp; ;SPMnbsp; ;SPMnbsp;
   r                105       ;SPMnbsp; ;SPMnbsp; ;SPMnbsp;
   tcl              108       ;SPMnbsp; ;SPMnbsp; ;SPMnbsp;
   v8javascript     109       ;SPMnbsp; ;SPMnbsp; ;SPMnbsp;
   ;SPMnbsp;        ;SPMnbsp; ;SPMnbsp; ;SPMnbsp; ;SPMnbsp;

   We hope to assemble these tests into a unified suite which can be used
   by the entire PostgreSQL PL community. We hope that this can help us
   all improve performance, improve cooperation across the PL space, and
   help us work together to drive improvement in PostgreSQL to support the
   PL implementations.

Performance

   We used these tests for benchmarking pl/dotnet. We will now present
   these results.

   It is important first to say that these benchmarks were not designed to
   fairly (or unfairly) evaluate the performance of other languages.
   Rather, they were intended to help us explore other languages' handling
   of PostgreSQL datatypes, understand pl/dotnet's performance, and find
   our own problems. They cover a wide range of stored procedure types and
   functionality, but they are not intended (and probablly cannot be)
   representative of the actual performance experienced by users, which
   will of course depend on the particular features which they use. We
   merely built the tests we needed for comparison, ran them, and
   benchmarked pl/dotnet's performance against them.

   Under these tests, pl/dotnet's performance compared to the other
   procedural languages was good. We think it was especially good
   considering that we have barely started optimizing; significant
   improvements remain.

   To compute total performance, we equally weighted each test and
   compared pl/dotnet against the other PL in question. First, a summary:

   CAPTION: Table 4: Comparison of the execution time in relation to
   pl/dotnet.

   gray!25 Programming Language Execution time ;SPMnbsp; ;SPMnbsp;
   ;SPMnbsp;
   pl/pgsql                     93.80          ;SPMnbsp; ;SPMnbsp; ;SPMnbsp;
   pl/fsharp                    101.56         ;SPMnbsp; ;SPMnbsp; ;SPMnbsp;
   pl/perl                      109.13         ;SPMnbsp; ;SPMnbsp; ;SPMnbsp;
   pl/python                    110.95         ;SPMnbsp; ;SPMnbsp; ;SPMnbsp;
   pl/tcl                       130.23         ;SPMnbsp; ;SPMnbsp; ;SPMnbsp;
   pl/lua                       133.70         ;SPMnbsp; ;SPMnbsp; ;SPMnbsp;
   pl/java                      138.47         ;SPMnbsp; ;SPMnbsp; ;SPMnbsp;
   pl/v8                        185.62         ;SPMnbsp; ;SPMnbsp; ;SPMnbsp;
   pl/r                         188.15         ;SPMnbsp; ;SPMnbsp; ;SPMnbsp;
   ;SPMnbsp;                    ;SPMnbsp;      ;SPMnbsp; ;SPMnbsp; ;SPMnbsp;

   <#302#>fig:comparison<#302#> shows the graphs of the relative
   performance of each language. <#303#>fig:heatmap<#303#> is the more
   detailed graph showing relative performance for each test in a heatmap.

   CAPTION: <#1599#>Figure<#1599#>: <#1600#>

   Figure : Performance graphs for pl/csharp compared to other PostgreSQL
   Procedural Languages
   <#1600#>
   #math52##tex2html_wrap753#

   CAPTION: <#1603#>Figure<#1603#>: <#1604#>

   Figure : Performance heatmap for all PostgreSQL Procedural Languages
   plus pl/csharp and pl/fsharp
   <#1604#>
   #math53##tex2html_wrap761#

   As you can see, pl/dotnet is faster than every other PL, with the
   exception of pl/pgsql. pl/pgsql has always been the fastest language in
   PostgreSQL, because its native datatype representation is the
   PostgreSQL representation, so it does not need to perform any data
   conversions.

   Our results had been advantaged by a small number of tests with
   recursive functions, which .NET handles well and which pl/pgsql
   apparently does not. We think recursive functions are important,
   especially for functional programming. However, given that they heavily
   skewed the results, we have excluded them from this dataset and from
   the resulting performance figures.

   We are pleased that our performance against pl/pgsql is so relatively
   strong, even with our having excluded the recursive tests. We will be
   trying to reach parity or surpass it.

   Across all language comparisons, there are a small number of tests
   where pl/dotnet performance is relatively bad, and these are the array
   tests. This is caused by the Npgsql object representation of
   variably-dimensioned arrays.

   The fact that PostgreSQL enforces neither the specified array size nor
   the specified array dimension is unfortunate for languages like C#
   which feature very fast array support but which, in the absence of
   fixed dimensionality, must fall back on cubersome object
   representations even for the common case of a single-dimensional array.

   As mentioned previously, we have thoughts for how we can improve array
   performance in pl/dotnet, perhaps significantly. Further, PostgreSQL
   could (and in our opinion should) be updated to enforce the functional
   and schema specifications of array dimension. We recognize that this
   would be a large change, but it would improve type safety and eliminate
   many unnecessary SQL bugs.

   For the time being, our goal remains 100 Npgsql compatibility, and we
   are willing to suffer the moderate performance impact of its array
   handling in order to preserve the greater goal of code mobility. Any
   performance enhancements along these lines in the future will be
   optional, with the default behavior remaining Npgsql-compatibile.

Type support

   We consider 46 PostgreSQL types to be non-system types, intended for
   users. Of these, we support 38 for them, and we have a clear roadmap to
   support all 45.

   Numerous of the PL implementations for scripting languages, such as
   pl/python and pl/tcl, achieve type support by passing the PostgreSQL
   string representation to their functions for most or all data types.
   This nominally achieves full type support, but at the cost of pushing
   ambiguity and processing work onto the developer, as well as
   significant run-time overhead. We do not consider this to be
   <#315#>native<#315#> support.

   pl/dotnet and pl/java map PostgreSQL values into their platform's
   corresonding native type. Here, we were greatly aided by the existence
   of Npgsql, which already has extensive mapping of the PostgreSQL type
   system to the .NETtype system. Leveraging their work, we are able to
   have the greatest range of native type support of any external
   procedural language in PostgreSQL.

   We still have four gaps in our type coverage: the Numeric type;
   composite types, also known as record types; enumerated types
   (<#316#>ENUM<#316#>); and multirange support for all five range types.
   (Multirange will be a single, generic implementation.)

   We indend to add all of these, which would make us the first external
   procedural language with 100 native support of all PostgreSQL user
   types.

                                   Conclusion

   We believe pl/dotnet is an interesting contribution to the PostgreSQL
   and .NETecosystems. We hope that PostgreSQL users will find it useful.
   We welcome feedback on the project, and we look forward to improving
   it.

   We thank the authors of .NET, PostgreSQL, and Npgsql for their work,
   without which this project would not be possible.

References

   #1#

Contents

                            About this document ...

   The pl/dotnet extension to PostgreSQL, v0.9

   This document was generated using the [24]LaTeX2HTML translator Version
   2023 (Released January 1, 2023)

   The command line arguments were:
   latex2html -split 0 pldotnet-whitepaper-dec22.tex

   The translation was initiated on 2023-05-29
     __________________________________________________________________

    <#1732#>Footnotes<#1732#>

   ... ASP.NET[25]^
          <#59#>[26]https://dotnet.microsoft.com/en-us/apps/aspnet<#59#>

   ... PL/SQL[27]^
          <#60#>[28]http://www.orafaq.com/wiki/PL/SQL_FAQ<#60#>

   ... T-SQL[29]^
          <#61#>[30]https://learn.microsoft.com/en-us/sql/t-sql/language-r
          eference?view=sql-server-ver16<#61#>

   ... PL[31]^
          <#62#>[32]https://www.ibm.com/docs/en/db2/11.1?topic=support-pls
          ql-features<#62#>

   ... Npgsql[33]^
          <#75#>[34]https://www.npgsql.org/doc/types/basic.html<#75#>

   ... PostgreSQL[35]^
          <#328#>We here count code in C/C++ as well as the native
          language, with the exception of plpgsql; we do not count their
          PL-specific SQL code, which is unusually difficult to
          differentiate. Lines of code were counted using version 1.94 of
          the CLOC tool.<#328#>

   ... dimension[36]^
          <#359#>Up to the hard limit (<#329#>MAXDIM<#329#>) of
          [37]6.<#359#>

   ... Bullseye[38]^
          <#199#>Ride like the wind, Bullseye!<#199#>

   ... Contexts[39]^
          <#204#>[40]https://learn.microsoft.com/en-us/dotnet/api/system.r
          untime.loader.assemblyloadcontext?view=net-7.0<#204#>

   ... AppDomain[41]^
          <#205#>[42]https://learn.microsoft.com/en-us/dotnet/core/porting
          /net-framework-tech-unavailable<#205#>

   ... Cpplint[43]^
          <#208#>[44]https://github.com/cpplint/cpplint<#208#>

   ... StyleCop[45]^
          <#209#>[46]https://github.com/DotNetAnalyzers/StyleCopAnalyzers<
          #209#>

   ... SonarLint[47]^
          <#210#>[48]https://rules.sonarsource.com/csharp<#210#>

   ... C\#.[49]^
          <#221#>The details of this handling are still evolving for F#,
          because of the differences between F# Compiler Services and
          Roslyn.<#221#>

   ... datums[50]^
          <#345#>We here refer to the plural of a PostgreSQL type
          <#222#>Datum<#222#> as <#223#>Datums<#223#> in order to
          differentiate them technically from the more generic
          <#224#>Data<#224#>.<#345#>

   ... Roslyn[51]^
          <#226#>[52]https://learn.microsoft.com/en-us/dotnet/csharp/rosly
          n-sdk/<#226#>

   ...[53]^
          <#227#>[54]https://github.com/dotnet/roslyn<#227#>

   ...<#230#>FCS<#230#>)[55]^
          <#231#>[56]https://fsharp.github.io/fsharp-compiler-docs/fcs/<#2
          31#>

   ... copied.[57]^
          <#233#>[58]https://learn.microsoft.com/en-us/dotnet/standard/mem
          ory-and-spans/<#233#>

References

   1. mailto:tlewis@brickabode.com
   2. file:///Users/toddlewis/dev/pldotnet/src_private/docs/pldotnet-whitepaper-dec22/pldotnet-whitepaper-dec22.html#foot323
   3. file:///Users/toddlewis/dev/pldotnet/src_private/docs/pldotnet-whitepaper-dec22/pldotnet-whitepaper-dec22.html#foot324
   4. file:///Users/toddlewis/dev/pldotnet/src_private/docs/pldotnet-whitepaper-dec22/pldotnet-whitepaper-dec22.html#foot325
   5. file:///Users/toddlewis/dev/pldotnet/src_private/docs/pldotnet-whitepaper-dec22/pldotnet-whitepaper-dec22.html#foot326
   6. file:///Users/toddlewis/dev/pldotnet/src_private/docs/pldotnet-whitepaper-dec22/pldotnet-whitepaper-dec22.html#foot327
   7. file:///Users/toddlewis/dev/pldotnet/src_private/docs/pldotnet-whitepaper-dec22/<tex2html_cr_mark
   8. file:///Users/toddlewis/dev/pldotnet/src_private/docs/pldotnet-whitepaper-dec22/pldotnet-whitepaper-dec22.html#foot328
   9. file:///Users/toddlewis/dev/pldotnet/src_private/docs/pldotnet-whitepaper-dec22/<tex2html_cr_mark
  10. file:///Users/toddlewis/dev/pldotnet/src_private/docs/pldotnet-whitepaper-dec22/pldotnet-whitepaper-dec22.html#foot359
  11. https://www.postgresql.org/docs/15/arrays.html
  12. file:///Users/toddlewis/dev/pldotnet/src_private/docs/pldotnet-whitepaper-dec22/pldotnet-whitepaper-dec22.html#foot199
  13. file:///Users/toddlewis/dev/pldotnet/src_private/docs/pldotnet-whitepaper-dec22/pldotnet-whitepaper-dec22.html#foot339
  14. file:///Users/toddlewis/dev/pldotnet/src_private/docs/pldotnet-whitepaper-dec22/pldotnet-whitepaper-dec22.html#foot340
  15. file:///Users/toddlewis/dev/pldotnet/src_private/docs/pldotnet-whitepaper-dec22/pldotnet-whitepaper-dec22.html#foot341
  16. file:///Users/toddlewis/dev/pldotnet/src_private/docs/pldotnet-whitepaper-dec22/pldotnet-whitepaper-dec22.html#foot342
  17. file:///Users/toddlewis/dev/pldotnet/src_private/docs/pldotnet-whitepaper-dec22/pldotnet-whitepaper-dec22.html#foot343
  18. file:///Users/toddlewis/dev/pldotnet/src_private/docs/pldotnet-whitepaper-dec22/pldotnet-whitepaper-dec22.html#foot221
  19. file:///Users/toddlewis/dev/pldotnet/src_private/docs/pldotnet-whitepaper-dec22/pldotnet-whitepaper-dec22.html#foot345
  20. file:///Users/toddlewis/dev/pldotnet/src_private/docs/pldotnet-whitepaper-dec22/pldotnet-whitepaper-dec22.html#foot346
  21. file:///Users/toddlewis/dev/pldotnet/src_private/docs/pldotnet-whitepaper-dec22/pldotnet-whitepaper-dec22.html#foot347
  22. file:///Users/toddlewis/dev/pldotnet/src_private/docs/pldotnet-whitepaper-dec22/pldotnet-whitepaper-dec22.html#foot348
  23. file:///Users/toddlewis/dev/pldotnet/src_private/docs/pldotnet-whitepaper-dec22/pldotnet-whitepaper-dec22.html#foot349
  24. http://www.latex2html.org/
  25. file:///Users/toddlewis/dev/pldotnet/src_private/docs/pldotnet-whitepaper-dec22/pldotnet-whitepaper-dec22.html#tex2html2
  26. https://dotnet.microsoft.com/en-us/apps/aspnet
  27. file:///Users/toddlewis/dev/pldotnet/src_private/docs/pldotnet-whitepaper-dec22/pldotnet-whitepaper-dec22.html#tex2html4
  28. http://www.orafaq.com/wiki/PL/SQL_FAQ
  29. file:///Users/toddlewis/dev/pldotnet/src_private/docs/pldotnet-whitepaper-dec22/pldotnet-whitepaper-dec22.html#tex2html6
  30. https://learn.microsoft.com/en-us/sql/t-sql/language-reference?view=sql-server-ver16
  31. file:///Users/toddlewis/dev/pldotnet/src_private/docs/pldotnet-whitepaper-dec22/pldotnet-whitepaper-dec22.html#tex2html8
  32. https://www.ibm.com/docs/en/db2/11.1?topic=support-plsql-features
  33. file:///Users/toddlewis/dev/pldotnet/src_private/docs/pldotnet-whitepaper-dec22/pldotnet-whitepaper-dec22.html#tex2html10
  34. https://www.npgsql.org/doc/types/basic.html
  35. file:///Users/toddlewis/dev/pldotnet/src_private/docs/pldotnet-whitepaper-dec22/pldotnet-whitepaper-dec22.html#tex2html12
  36. file:///Users/toddlewis/dev/pldotnet/src_private/docs/pldotnet-whitepaper-dec22/pldotnet-whitepaper-dec22.html#tex2html15
  37. https://github.com/postgres/postgres/blob/master/src/include/utils/array.h#L75
  38. file:///Users/toddlewis/dev/pldotnet/src_private/docs/pldotnet-whitepaper-dec22/pldotnet-whitepaper-dec22.html#tex2html17
  39. file:///Users/toddlewis/dev/pldotnet/src_private/docs/pldotnet-whitepaper-dec22/pldotnet-whitepaper-dec22.html#tex2html18
  40. https://learn.microsoft.com/en-us/dotnet/api/system.runtime.loader.assemblyloadcontext?view=net-7.0
  41. file:///Users/toddlewis/dev/pldotnet/src_private/docs/pldotnet-whitepaper-dec22/pldotnet-whitepaper-dec22.html#tex2html20
  42. https://learn.microsoft.com/en-us/dotnet/core/porting/net-framework-tech-unavailable
  43. file:///Users/toddlewis/dev/pldotnet/src_private/docs/pldotnet-whitepaper-dec22/pldotnet-whitepaper-dec22.html#tex2html22
  44. https://github.com/cpplint/cpplint
  45. file:///Users/toddlewis/dev/pldotnet/src_private/docs/pldotnet-whitepaper-dec22/pldotnet-whitepaper-dec22.html#tex2html24
  46. https://github.com/DotNetAnalyzers/StyleCopAnalyzers
  47. file:///Users/toddlewis/dev/pldotnet/src_private/docs/pldotnet-whitepaper-dec22/pldotnet-whitepaper-dec22.html#tex2html26
  48. https://rules.sonarsource.com/csharp
  49. file:///Users/toddlewis/dev/pldotnet/src_private/docs/pldotnet-whitepaper-dec22/pldotnet-whitepaper-dec22.html#tex2html28
  50. file:///Users/toddlewis/dev/pldotnet/src_private/docs/pldotnet-whitepaper-dec22/pldotnet-whitepaper-dec22.html#tex2html29
  51. file:///Users/toddlewis/dev/pldotnet/src_private/docs/pldotnet-whitepaper-dec22/pldotnet-whitepaper-dec22.html#tex2html30
  52. https://learn.microsoft.com/en-us/dotnet/csharp/roslyn-sdk/
  53. file:///Users/toddlewis/dev/pldotnet/src_private/docs/pldotnet-whitepaper-dec22/pldotnet-whitepaper-dec22.html#tex2html32
  54. https://github.com/dotnet/roslyn
  55. file:///Users/toddlewis/dev/pldotnet/src_private/docs/pldotnet-whitepaper-dec22/pldotnet-whitepaper-dec22.html#tex2html34
  56. https://fsharp.github.io/fsharp-compiler-docs/fcs/
  57. file:///Users/toddlewis/dev/pldotnet/src_private/docs/pldotnet-whitepaper-dec22/pldotnet-whitepaper-dec22.html#tex2html36
  58. https://learn.microsoft.com/en-us/dotnet/standard/memory-and-spans/

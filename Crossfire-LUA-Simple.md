@startuml

title "Simple Command Message Flow"

actor User
boundary "LUA" as LUA
control "TX Module" as TX

User -> LUA : Enter
LUA -> TX : send 'Start (1)'
TX -> TX : set status 'Running (2)'
TX -> LUA : return status chunk 0
loop #LightBlue until all chunks read
    LUA -> TX : send 'Poll (6)'
    TX -> LUA : return next chunk
end
group #LightGreen Repeating Until status == 'Stopped (0)'
    group #Gold Optional
        User -> LUA : Return
        LUA -> TX : send 'Stop (5)'
        TX -> TX : stop task; set status 'Stopped (0)'
        TX -> LUA : return status chunk 0
        loop #LightBlue until all chunks read
            LUA -> TX : send 'Poll (6)'
            TX -> LUA : return next chunk
        end
    end
    
    LUA -> LUA : wait for timeout period (ms)
    LUA -> TX : send 'Poll (6)'
    TX -> TX : get updated status
    TX -> LUA : return status chunk 0
    loop #LightBlue until all chunks read
        LUA -> TX : send 'Poll (6)'
        TX -> LUA : return next chunk
    end
end
@enduml

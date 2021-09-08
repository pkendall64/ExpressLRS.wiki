@startuml

title "Confirmation Command Message Flow"

actor User
boundary "LUA" as LUA
control "TX Module" as TX

User -> LUA : Enter
LUA -> TX : send 'Start (1)'
TX -> TX : set status 'Confirmation (3)'
TX -> LUA : return status chunk 0
loop #LightBlue until all chunks read
    LUA -> TX : send 'Poll (6)'
    TX -> LUA : return next chunk
end

== Await Confirmation ==

alt #LightGreen Enter (Confirm)
    User -> LUA : Enter
    LUA -> TX : send 'Confimed (4)'
    TX -> TX : set status 'Running (2)'
    TX -> LUA : return status chunk 0
    loop #LightBlue until all chunks read
        LUA -> TX : send 'Poll (6)'
        TX -> LUA : return next chunk
    end
    group #ForestGreen Repeating Until status == 'Stopped (0)'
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
else #Pink Return (Exit)
    User -> LUA : Return
    LUA -> TX : send 'Stop (5)'
    TX -> TX : set status 'Running (2)'
    TX -> LUA : return status chunk 0
    loop #LightBlue until all chunks read
        LUA -> TX : send 'Poll (6)'
        TX -> LUA : return next chunk
    end
end

@enduml

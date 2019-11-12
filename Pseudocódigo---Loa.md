### PROCEDURE Algorithm ( shapes : ARRAY , high : NUMBER, wide : NUMBER, extensive : NUMBER);
    solutions : ARRAY
    otherSolution : ARRAY
    SORT(shape[VOLUMEN], DESCENDENTE )

    FOR index TO (4,7) DO
        shapes[0][index] = 0
    END

    FOR index TO (1, SIZE(shapes)) DO
        candidates : ARRAY

        IF SIZE(solutions) == 0 THEN
            is_Collision(shapes[index], candidates, solutions, high, wide, extensive)
        END

        FOR solution IN solutions DO
            FOR  status TO (3) DO
                IF (status == 0) THEN
                    shapes[index][X] = solution[X] + solution[LARGO]
                    shapes[index][Y] = solution[Y]
                    shapes[index][Z] = solution[Z]
                END

                IF (status == 1) THEN
                    shapes[index][X] = solution[X] 
                    shapes[index][Y] = solution[Y] + solution[ANCHO]
                    shapes[index][Z] = solution[Z]
                END

                IF (status == 2) THEN
                    shapes[index][X] = solution[X] 
                    shapes[index][Y] = solution[Y]
                    shapes[index][Z] = solution[Z] + solution[ALTO]
                END

                is_Collision(shapes[index], candidates, solutions,  high, wide, extensive)

            END
        
        END

        IF SIZE(candidates) > 0 THEN
            SORT(candidates[VOLUMEN], ASCENDENTE )

            IF candidates[0][VOLUMEN] == INF THEN
                otherSolution.APPEND(candidates[0])
            ELSE
                solutions.APPEND(candidates[0])
            END    
	    END
    END

    RETURN solutions , otherSolution
### END Algorithm
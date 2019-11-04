### PROCEDURE Algorithm ( shapes : ARRAY );

    solutions : ARRAY
    SORT(shape[VOLUMEN], ASCENDENTE )

    FOR index TO (4,7) DO
        shapes[0][index] = 0
    END

    solutions.APPEND(shapes[0])

    FOR index TO (1, SIZE(shapes)) DO
        candidates : ARRAY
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

                is_Collision(shapes[index], candidates, solutions)

            END
        
        END

        IF SIZE(candidates) > 0:
            SORT(candidates[VOLUMEN], ASCENDENTE )
            solutions.APPEND(candidates[0])
	    END
    END

    RETURN solutions

### END Algorithm
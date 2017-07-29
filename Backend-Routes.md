 Prefix Verb   URI Pattern                                                                            Controller#Action
    user_peak_shaving_plan_topologies GET    /users/:user_id/peak_shaving_plans/:peak_shaving_plan_id/topologies(.:format)          topologies#index
                                      POST   /users/:user_id/peak_shaving_plans/:peak_shaving_plan_id/topologies(.:format)          topologies#create
  new_user_peak_shaving_plan_topology GET    /users/:user_id/peak_shaving_plans/:peak_shaving_plan_id/topologies/new(.:format)      topologies#new
 edit_user_peak_shaving_plan_topology GET    /users/:user_id/peak_shaving_plans/:peak_shaving_plan_id/topologies/:id/edit(.:format) topologies#edit
      user_peak_shaving_plan_topology GET    /users/:user_id/peak_shaving_plans/:peak_shaving_plan_id/topologies/:id(.:format)      topologies#show
                                      PATCH  /users/:user_id/peak_shaving_plans/:peak_shaving_plan_id/topologies/:id(.:format)      topologies#update
                                      PUT    /users/:user_id/peak_shaving_plans/:peak_shaving_plan_id/topologies/:id(.:format)      topologies#update
                                      DELETE /users/:user_id/peak_shaving_plans/:peak_shaving_plan_id/topologies/:id(.:format)      topologies#destroy
              user_peak_shaving_plans GET    /users/:user_id/peak_shaving_plans(.:format)                                           peak_shaving_plans#index
                                      POST   /users/:user_id/peak_shaving_plans(.:format)                                           peak_shaving_plans#create
           new_user_peak_shaving_plan GET    /users/:user_id/peak_shaving_plans/new(.:format)                                       peak_shaving_plans#new
          edit_user_peak_shaving_plan GET    /users/:user_id/peak_shaving_plans/:id/edit(.:format)                                  peak_shaving_plans#edit
               user_peak_shaving_plan GET    /users/:user_id/peak_shaving_plans/:id(.:format)                                       peak_shaving_plans#show
                                      PATCH  /users/:user_id/peak_shaving_plans/:id(.:format)                                       peak_shaving_plans#update
                                      PUT    /users/:user_id/peak_shaving_plans/:id(.:format)                                       peak_shaving_plans#update
                                      DELETE /users/:user_id/peak_shaving_plans/:id(.:format)                                       peak_shaving_plans#destroy
                          user_meters GET    /users/:user_id/meters(.:format)                                                       meters#index
                                      POST   /users/:user_id/meters(.:format)                                                       meters#create
                       new_user_meter GET    /users/:user_id/meters/new(.:format)                                                   meters#new
                           edit_meter GET    /meters/:id/edit(.:format)                                                             meters#edit
                                meter GET    /meters/:id(.:format)                                                                  meters#show
                                      PATCH  /meters/:id(.:format)                                                                  meters#update
                                      PUT    /meters/:id(.:format)                                                                  meters#update
                                      DELETE /meters/:id(.:format)                                                                  meters#destroy
   user_sem3_gateway_sem3_controllers GET    /users/:user_id/sem3_gateways/:sem3_gateway_id/sem3_controllers(.:format)              sem3_controllers#index
                                      POST   /users/:user_id/sem3_gateways/:sem3_gateway_id/sem3_controllers(.:format)              sem3_controllers#create
new_user_sem3_gateway_sem3_controller GET    /users/:user_id/sem3_gateways/:sem3_gateway_id/sem3_controllers/new(.:format)          sem3_controllers#new
                 edit_sem3_controller GET    /sem3_controllers/:id/edit(.:format)                                                   sem3_controllers#edit
                      sem3_controller GET    /sem3_controllers/:id(.:format)                                                        sem3_controllers#show
                                      PATCH  /sem3_controllers/:id(.:format)                                                        sem3_controllers#update
                                      PUT    /sem3_controllers/:id(.:format)                                                        sem3_controllers#update
                                      DELETE /sem3_controllers/:id(.:format)                                                        sem3_controllers#destroy
                   user_sem3_gateways GET    /users/:user_id/sem3_gateways(.:format)                                                sem3_gateways#index
                                      POST   /users/:user_id/sem3_gateways(.:format)                                                sem3_gateways#create
                new_user_sem3_gateway GET    /users/:user_id/sem3_gateways/new(.:format)                                            sem3_gateways#new
               edit_user_sem3_gateway GET    /users/:user_id/sem3_gateways/:id/edit(.:format)                                       sem3_gateways#edit
                    user_sem3_gateway GET    /users/:user_id/sem3_gateways/:id(.:format)                                            sem3_gateways#show
                                      PATCH  /users/:user_id/sem3_gateways/:id(.:format)                                            sem3_gateways#update
                                      PUT    /users/:user_id/sem3_gateways/:id(.:format)                                            sem3_gateways#update
                                      DELETE /users/:user_id/sem3_gateways/:id(.:format)                                            sem3_gateways#destroy
              user_evse_gateway_evses GET    /users/:user_id/evse_gateways/:evse_gateway_id/evses(.:format)                         evses#index
                                      POST   /users/:user_id/evse_gateways/:evse_gateway_id/evses(.:format)                         evses#create
           new_user_evse_gateway_evse GET    /users/:user_id/evse_gateways/:evse_gateway_id/evses/new(.:format)                     evses#new
                            edit_evse GET    /evses/:id/edit(.:format)                                                              evses#edit
                                 evse GET    /evses/:id(.:format)                                                                   evses#show
                                      PATCH  /evses/:id(.:format)                                                                   evses#update
                                      PUT    /evses/:id(.:format)                                                                   evses#update
                                      DELETE /evses/:id(.:format)                                                                   evses#destroy
                   user_evse_gateways GET    /users/:user_id/evse_gateways(.:format)                                                evse_gateways#index
                                      POST   /users/:user_id/evse_gateways(.:format)                                                evse_gateways#create
                new_user_evse_gateway GET    /users/:user_id/evse_gateways/new(.:format)                                            evse_gateways#new
               edit_user_evse_gateway GET    /users/:user_id/evse_gateways/:id/edit(.:format)                                       evse_gateways#edit
                    user_evse_gateway GET    /users/:user_id/evse_gateways/:id(.:format)                                            evse_gateways#show
                                      PATCH  /users/:user_id/evse_gateways/:id(.:format)                                            evse_gateways#update
                                      PUT    /users/:user_id/evse_gateways/:id(.:format)                                            evse_gateways#update
                                      DELETE /users/:user_id/evse_gateways/:id(.:format)                                            evse_gateways#destroy
                                users GET    /users(.:format)                                                                       users#index
                                      POST   /users(.:format)                                                                       users#create
                             new_user GET    /users/new(.:format)                                                                   users#new
                            edit_user GET    /users/:id/edit(.:format)                                                              users#edit
                                 user GET    /users/:id(.:format)                                                                   users#show
                                      PATCH  /users/:id(.:format)                                                                   users#update
                                      PUT    /users/:id(.:format)                                                                   users#update
                                      DELETE /users/:id(.:format)                                                                   users#destroy
                         authenticate POST   /authenticate(.:format)                                                                authentication#authenticate
                                 root GET    /                                                                                      static_pages#home
                                login GET    /login(.:format)                                                                       sessions#new
                                      POST   /login(.:format)                                                                       sessions#create
                               logout DELETE /logout(.:format)                                                                      sessions#destroy
